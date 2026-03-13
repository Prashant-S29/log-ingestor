# Architecture — Log Ingestor & Query Interface

## Overview

This system is split into two responsibilities: ingesting high volumes of structured log data over HTTP, and providing a fast, filterable search interface over that data. The architecture is designed to never let write pressure affect read performance, and never let a slow database write block an incoming HTTP request.

All infrastructure services run locally via Docker Compose. The application layer is built entirely in the NestJS + TypeScript ecosystem.

---

## Goals & Design Principles

- The HTTP ingestor must always return quickly, regardless of database write speed.
- Search must be fast even at millions of log entries — no full table scans.
- Every bonus feature (date ranges, regex, real-time, RBAC) is a first-class concern in the architecture, not an afterthought.
- The entire system boots with a single `docker-compose up`.
- Code is organized by domain, not by file type.

---

## High-Level Architecture

```
Log Producer (test script)
        │
        ▼ POST /logs  (port 3000)
┌─────────────────────┐
│   NestJS HTTP Server │
│   (Ingestor Module)  │
└────────┬────────────┘
         │  enqueue
         ▼
┌─────────────────────┐
│   BullMQ Queue       │  ◄── backed by Redis
│   (log-ingest queue) │
└────────┬────────────┘
         │  bulk consume
         ▼
┌─────────────────────────────────────┐
│         Queue Worker (Consumer)      │
│  - bulk insert → PostgreSQL          │
│  - bulk index  → Elasticsearch       │
└─────────────────────────────────────┘

Query Interface (React UI)
        │
        ▼ GET /logs/search
┌─────────────────────┐
│   NestJS HTTP Server │
│   (Query Module)     │
│   hits Elasticsearch │
└─────────────────────┘

WebSocket Gateway (NestJS)
        │  emit "log.new" event
        ▼
   React UI (real-time feed)
```

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| HTTP Framework | NestJS + TypeScript | Controllers, modules, DI, guards |
| Primary Database | PostgreSQL | Source of truth, durable log storage |
| ORM | Drizzle ORM | Schema-as-code, migrations, fully type-safe query builder |
| Search Engine | Elasticsearch | Full-text search, filters, regex, date ranges |
| Queue | BullMQ | Async write buffering, batch processing |
| Queue Backend | Redis | BullMQ persistence and pub/sub |
| Frontend | React + Vite | Query interface UI |
| HTTP Client (FE) | TanStack Query | Data fetching, caching, refetch on interval |
| Real-time | NestJS WebSocket Gateway | Push new logs to connected UI clients |
| Auth | JWT + Passport.js | Stateless auth, role-based guards |
| Containerization | Docker + Docker Compose | Local orchestration of all services |
| Process Manager | NestJS (built-in) | Manages worker and HTTP server processes |

---

## Project Scaffolding

```
log-ingestor/
├── docker-compose.yml           # Spins up all services
├── .env                         # Environment variables
├── drizzle/
│   ├── schema.ts                # Log table definition, columns, indexes
│   └── migrations/              # Auto-generated SQL migration files
│
├── apps/
│   └── api/                     # Single NestJS application
│       ├── src/
│       │   ├── main.ts           # Bootstraps app on port 3000
│       │   ├── app.module.ts     # Root module, imports all feature modules
│       │   │
│       │   ├── ingestor/         # Log ingestion domain
│       │   │   ├── ingestor.module.ts
│       │   │   ├── ingestor.controller.ts   # POST /logs
│       │   │   ├── ingestor.service.ts      # Enqueues to BullMQ
│       │   │   ├── ingestor.processor.ts    # BullMQ worker — bulk writes
│       │   │   └── dto/
│       │   │       └── create-log.dto.ts    # Validates incoming payload
│       │   │
│       │   ├── query/            # Search & filter domain
│       │   │   ├── query.module.ts
│       │   │   ├── query.controller.ts      # GET /logs/search
│       │   │   ├── query.service.ts         # Builds ES query DSL
│       │   │   └── dto/
│       │   │       └── search-logs.dto.ts   # Filter params with validation
│       │   │
│       │   ├── gateway/          # Real-time WebSocket
│       │   │   ├── gateway.module.ts
│       │   │   └── logs.gateway.ts          # Emits events to UI on new logs
│       │   │
│       │   ├── auth/             # RBAC domain
│       │   │   ├── auth.module.ts
│       │   │   ├── auth.controller.ts       # POST /auth/login
│       │   │   ├── auth.service.ts          # Issues JWT
│       │   │   ├── jwt.strategy.ts          # Validates token
│       │   │   └── roles.guard.ts           # Enforces role on routes
│       │   │
│       │   └── shared/
│       │       ├── elasticsearch.module.ts  # ES client, global
│       │       ├── drizzle.service.ts       # Drizzle client + db instance, global
│       │       └── redis.module.ts          # BullMQ Redis connection
│       │
│       └── test/
│
└── frontend/                    # React query UI
    ├── src/
    │   ├── main.tsx
    │   ├── App.tsx
    │   ├── components/
    │   │   ├── SearchBar.tsx
    │   │   ├── FilterPanel.tsx
    │   │   ├── LogsTable.tsx
    │   │   ├── DateRangePicker.tsx
    │   │   └── RealTimeFeed.tsx
    │   └── hooks/
    │       ├── useLogs.ts         # TanStack Query — search endpoint
    │       └── useLogStream.ts    # WebSocket listener
    └── vite.config.ts
```

---

## Layer-by-Layer Breakdown

### 1. HTTP Ingestor Layer

**Entry point:** `POST /logs` on port 3000.

The controller receives a JSON payload matching the log schema, passes it through a DTO validator (class-validator), then hands it off to the ingestor service. The service does one thing: push the log onto the BullMQ queue. The HTTP response is returned immediately as `202 Accepted` — the request handler never touches the database directly.

This ensures the ingestor can absorb thousands of requests per second without blocking. The queue acts as a shock absorber between write spikes and database capacity.

The DTO validates all required fields — `level`, `message`, `resourceId`, `timestamp`, `traceId`, `spanId`, `commit`, and `metadata.parentResourceId` — rejecting malformed payloads before they enter the pipeline.

### 2. Queue & Worker Layer (BullMQ + Redis)

BullMQ maintains a Redis-backed queue called `log-ingest`. The ingestor service adds each log as a job to this queue.

A BullMQ processor (decorated with `@Processor`) runs as a worker inside the same NestJS process. It drains the queue in configurable batches (e.g. 100 jobs at a time) and performs two operations in parallel:

- A Drizzle `db.insert(logs).values(batch)` bulk insert into PostgreSQL
- An Elasticsearch `bulk` API call to index the same batch

Batch size and concurrency are tunable via environment variables. This is where the scalability under high volume comes from — instead of N individual writes, the system performs one bulk write per batch.

If either write fails, BullMQ handles retries with configurable backoff. Failed jobs beyond the retry limit land in a dead-letter queue for inspection.

### 3. Storage Layer

**PostgreSQL (via Drizzle ORM)** is the durable store. The `logs` table and all column definitions live in `drizzle/schema.ts` as plain TypeScript — no proprietary schema language. `parentResourceId` is stored as a flattened column (not a JSON blob) to allow indexed queries. Indexes are defined directly in the schema file on: `level`, `resourceId`, `traceId`, `spanId`, `commit`, `timestamp`, and `parentResourceId`. Migrations are generated via `drizzle-kit generate` and applied with `drizzle-kit migrate`.

**Elasticsearch** is the search engine. An index called `logs` is created on startup with a mapping that defines `message` as a `text` field (for full-text search) and all other fields as `keyword` (for exact/filter queries), except `timestamp` which is a `date` type. This mapping is what enables efficient filtering, date range queries, regex, and combined filters.

PostgreSQL is the source of truth. Elasticsearch is the read replica for search. If ES goes down and is rebuilt, it can be rehydrated from Postgres.

### 4. Query Layer

**Entry point:** `GET /logs/search` with query parameters for all filters.

The query service receives validated filter params and constructs an Elasticsearch Query DSL object dynamically. Each provided filter adds a clause to a `bool` query:

- `message` → `match` query (full-text)
- `level`, `resourceId`, `traceId`, `spanId`, `commit`, `parentResourceId` → `term` queries (exact match on keyword fields)
- `timestamp` range → `range` query with `gte` / `lte`
- Regex fields → `regexp` query on keyword fields

Multiple filters combine naturally inside the `bool.must` array. Results are paginated and returned as JSON.

The query layer never touches PostgreSQL. All search goes through Elasticsearch.

### 5. Real-time Layer (WebSocket Gateway)

A NestJS WebSocket gateway runs alongside the HTTP server on the same port (using socket.io adapter). When the BullMQ worker successfully processes a batch, it emits a `log.new` event through the gateway to all connected clients.

The React frontend maintains a WebSocket connection and appends incoming logs to the live feed without polling. This covers the real-time ingestion and searching bonus feature.

### 6. Auth Layer (RBAC)

Two roles are defined: `admin` and `viewer`.

- `admin` — can call `POST /logs` (ingest) and `GET /logs/search` (query)
- `viewer` — can only call `GET /logs/search`

Auth flow: `POST /auth/login` with credentials returns a signed JWT. All protected routes require a `Bearer` token in the `Authorization` header. A custom `RolesGuard` (implementing NestJS `CanActivate`) reads the role from the JWT payload and compares it against the `@Roles()` decorator on the route handler.

Passport's `JwtStrategy` handles token verification. Credentials for seeded users are defined in environment variables for simplicity.

### 7. Frontend Query Interface

A React + Vite SPA served from a separate container on port 5173 (or served as static files from NestJS in production mode).

The UI provides:

- A full-text search bar that queries `message` via the search endpoint
- A filter panel with dropdowns/inputs for each of the 8 filterable fields
- A date range picker for timestamp filtering (bonus)
- A regex toggle that switches `match` queries to `regexp` mode (bonus)
- A results table showing all log fields with pagination
- A real-time feed panel showing logs as they arrive via WebSocket (bonus)
- A login screen with JWT-based session stored in memory (not localStorage) (bonus RBAC)

TanStack Query manages the search request lifecycle — caching results, deduplicating rapid filter changes via debounce, and refetching on demand.

---

## Docker Compose Services

All services run locally via Docker Compose. The `docker-compose.yml` defines:

**postgres** — PostgreSQL 15, exposed on port 5432. Data persisted via a named volume. The NestJS app runs Prisma migrations on startup before accepting requests.

**elasticsearch** — Elasticsearch 8.x (single-node, security disabled for local dev), exposed on port 9200. The app creates the `logs` index with correct mappings on startup if it does not exist.

**redis** — Redis 7, exposed on port 6379. Used exclusively by BullMQ.

**api** — The NestJS application, exposed on port 3000. Depends on postgres, elasticsearch, redis. Runs `drizzle-kit migrate` then starts the server.

**frontend** — The React Vite app, exposed on port 5173. Proxies `/api` requests to the api service.

Startup order is controlled via `depends_on` with health checks on postgres and redis so the API does not start before its dependencies are ready.

---

## Environment Variables

All configuration is externalized into a `.env` file at the project root:

- `DATABASE_URL` — Drizzle/postgres connection string for PostgreSQL
- `ELASTICSEARCH_URL` — ES node URL
- `REDIS_URL` — Redis connection string
- `JWT_SECRET` — Secret for signing JWTs
- `BULL_BATCH_SIZE` — Number of jobs to drain per worker tick (default: 100)
- `BULL_CONCURRENCY` — Worker concurrency (default: 5)
- `ADMIN_USER` / `ADMIN_PASSWORD` — Seeded admin credentials
- `VIEWER_USER` / `VIEWER_PASSWORD` — Seeded viewer credentials

---

## Data Flow Summary (End to End)

1. Test script sends `POST /logs` with a JSON log payload to port 3000.
2. NestJS controller validates the DTO and calls the ingestor service.
3. Ingestor service pushes the job onto the BullMQ `log-ingest` queue. Returns `202`.
4. BullMQ worker accumulates jobs and fires a batch when it hits the batch size or a time threshold.
5. Worker calls Drizzle `db.insert` → PostgreSQL and Elasticsearch `bulk` → ES index in parallel.
6. Worker emits a `log.new` WebSocket event for each processed batch.
7. Connected React clients receive the event and append logs to the real-time feed.
8. User searches via the React UI → `GET /logs/search?message=Failed+to+connect&level=error`.
9. Query service builds an ES bool query and returns matching logs with pagination.

---

## Scalability Considerations

The architecture is designed to scale each layer independently:

- The HTTP ingestor is stateless and can run as multiple replicas behind a load balancer. BullMQ ensures jobs are processed exactly once across workers.
- The queue depth in Redis absorbs write bursts without backpressure reaching the HTTP layer.
- Elasticsearch scales horizontally with additional nodes and shards.
- PostgreSQL can be moved to a replica setup (one write primary, one read replica) if write throughput becomes a bottleneck, though the BullMQ batching largely mitigates this.
- The frontend is a static SPA and can be served from a CDN.

---

## Deployment (Local)

```
git clone <repo>
cd log-ingestor
cp .env.example .env
docker-compose up --build
```

- Ingestor available at: http://localhost:3000
- Query API available at: http://localhost:3000/logs/search
- Frontend UI available at: http://localhost:5173
- BullMQ dashboard (optional — Bull Board): http://localhost:3000/admin/queues

Drizzle migrations and Elasticsearch index setup run automatically on container start.
