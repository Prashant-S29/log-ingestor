# Milestones — Log Ingestor & Query Interface

## Ground Rules

- Every milestone produces a **fully working, testable slice** of the system.
- A milestone is only complete when every task in it is checked off.
- Starting a new milestone must never break anything delivered in a prior one.
- Each milestone builds strictly on top of the previous — no skipping.
- Status legend: `[ ]` not started · `[x]` done · `[~]` in progress

---

## M0 — Project Skeleton & Infrastructure

**Goal:** The repo exists, all services boot via Docker Compose, and the NestJS app starts on port 3000. No business logic yet — just the foundation everything else will be built on.

**What gets validated:** `docker-compose up` runs without errors. `GET /health` returns 200. Postgres, Redis, and Elasticsearch are reachable from the API container.

### Tasks

- [ ] Initialise the NestJS project with TypeScript strict mode
- [ ] Set up the monorepo structure (`apps/api`, `frontend/`)
- [ ] Create `docker-compose.yml` with services: `postgres`, `elasticsearch`, `redis`, `api`, `frontend`
- [ ] Add health checks on `postgres` and `redis` so `api` waits for them before starting
- [ ] Configure `.env` and `.env.example` with all required variables
- [ ] Set up Drizzle ORM — install `drizzle-orm`, `drizzle-kit`, and the `postgres` driver
- [ ] Create `drizzle/schema.ts` with the `logs` table (all columns, all indexes, `parentResourceId` flattened)
- [ ] Create `drizzle.service.ts` in `shared/` — initialises and exports the `db` instance
- [ ] Wire `drizzle-kit migrate` to run automatically on API container startup
- [ ] Set up the Elasticsearch client in `shared/elasticsearch.module.ts`
- [ ] Write an `onModuleInit` hook that creates the `logs` ES index with correct field mappings if it does not exist
- [ ] Set up the Redis connection in `shared/redis.module.ts` for BullMQ
- [ ] Add `GET /health` endpoint that pings Postgres, ES, and Redis and returns their status
- [ ] Scaffold all empty feature modules: `ingestor`, `query`, `gateway`, `auth`
- [ ] Vite + React frontend scaffolded and served from the `frontend` container on port 5173

---

## M1 — Log Ingestion (Core)

**Goal:** `POST /logs` accepts a valid log payload, validates it, and persists it directly to PostgreSQL. No queue yet — synchronous write. This proves the schema, DTO, and DB layer all work end to end.

**What gets validated:** Posting the sample log payload returns `201`. The row appears in the `logs` table. Posting a malformed payload returns `400` with a validation error.

**Does not break:** M0 — health endpoint still works, all services still boot.

### Tasks

- [ ] Create `CreateLogDto` with `class-validator` decorators for all 8 fields including `metadata.parentResourceId`
- [ ] Create `IngestorController` with `POST /logs` route
- [ ] Create `IngestorService` with a direct Drizzle insert (synchronous for now)
- [ ] Return `201 Created` with the inserted log id on success
- [ ] Return `400 Bad Request` with field-level errors on invalid payload
- [ ] Write a manual test: post the sample payload from the assignment, verify row in DB

---

## M2 — Async Write Pipeline (BullMQ)

**Goal:** Replace the synchronous DB write from M1 with an async queue. `POST /logs` enqueues the job and returns `202 Accepted` immediately. A BullMQ worker drains the queue and bulk-inserts into PostgreSQL in batches.

**What gets validated:** `POST /logs` returns `202` instantly. Logs still appear in the DB after a short delay. Sending 1000 logs in rapid succession — all land in the DB without errors.

**Does not break:** M1 contract — `POST /logs` still accepts the same payload and validates the same way. The response code changes from `201` to `202` (intentional upgrade).

### Tasks

- [ ] Install and configure `@nestjs/bullmq` and `bullmq`
- [ ] Register the `log-ingest` queue in `IngestorModule`
- [ ] Update `IngestorService` to enqueue the job instead of writing directly
- [ ] Create `IngestorProcessor` decorated with `@Processor('log-ingest')`
- [ ] Implement batch draining in the processor — collect jobs up to `BULL_BATCH_SIZE`, then bulk insert via Drizzle
- [ ] Configure `BULL_CONCURRENCY` and `BULL_BATCH_SIZE` from environment variables
- [ ] Add retry logic with exponential backoff for failed bulk inserts
- [ ] Add a dead-letter queue for jobs that exceed the retry limit
- [ ] (Optional) Mount Bull Board at `GET /admin/queues` for queue inspection

---

## M3 — Elasticsearch Indexing

**Goal:** Every log that the BullMQ worker writes to PostgreSQL also gets bulk-indexed into Elasticsearch. PostgreSQL remains the source of truth. ES is the read layer.

**What gets validated:** After posting logs, they appear in both the `logs` PG table and the `logs` ES index. The ES index has the correct field mappings (message as `text`, others as `keyword`, timestamp as `date`).

**Does not break:** M2 — the queue, worker, and PG write pipeline are untouched. ES indexing is additive inside the worker's batch processing step.

### Tasks

- [ ] Add a `bulk` Elasticsearch index call inside `IngestorProcessor` alongside the existing Drizzle insert — both run in `Promise.all`
- [ ] Confirm ES field mappings on the `logs` index match the design (set in M0 `onModuleInit`)
- [ ] Handle ES bulk indexing errors independently — a failed ES index must not roll back the PG insert
- [ ] Write a manual test: post logs, query ES directly via `GET /logs/_search` to confirm documents appear

---

## M4 — Query API (Search & Filters)

**Goal:** `GET /logs/search` accepts filter parameters and returns matching logs from Elasticsearch. All 8 filter fields work. Multiple filters can be combined. This is the core of the query interface.

**What gets validated:** All sample queries from the assignment return correct results. Combining two or more filters works correctly. An empty query returns the most recent logs paginated.

**Does not break:** M1–M3 — ingestion pipeline is completely separate from the query path.

### Tasks

- [ ] Create `SearchLogsDto` with optional query params for all 8 fields plus `page` and `limit`
- [ ] Create `QueryController` with `GET /logs/search` route
- [ ] Create `QueryService` that builds an ES `bool` query dynamically:
  - `message` → `match` query
  - `level`, `resourceId`, `traceId`, `spanId`, `commit`, `parentResourceId` → `term` queries
  - `timestampFrom` + `timestampTo` → `range` query (bonus date range)
  - All active filters combined in `bool.must`
- [ ] Return paginated results with total count, page, and limit in the response envelope
- [ ] Validate all 4 sample queries from the assignment return correct results

---

## M5 — Regex & Advanced Search (Bonus)

**Goal:** Add a `regex=true` query param that switches applicable filters from exact/match queries to `regexp` queries in ES. Users can search with patterns like `Failed.*DB` in the message field.

**What gets validated:** `GET /logs/search?message=Failed.*connect&regex=true` returns the expected logs. Non-regex requests still behave exactly as in M4.

**Does not break:** M4 — regex is an additive query param. When absent or false, query building is identical to M4.

### Tasks

- [ ] Add `regex: boolean` (optional, default `false`) to `SearchLogsDto`
- [ ] Update `QueryService` — when `regex=true`, switch `match` → `regexp` for `message` and `term` → `regexp` for keyword fields
- [ ] Add input validation — reject regex patterns that would cause ES to throw (excessively complex patterns)
- [ ] Test: regex search on `message`, regex search on `resourceId`, confirm non-regex path unchanged

---

## M6 — Query Interface UI (Frontend)

**Goal:** The React frontend has a functional search and filter UI that talks to `GET /logs/search`. Users can search, filter, paginate, and see results in a table.

**What gets validated:** Opening `localhost:5173` shows a working UI. Typing in the search bar returns results. Each filter field works. Combining filters works. Pagination works.

**Does not break:** M1–M5 — frontend is purely additive. It only calls existing API endpoints.

### Tasks

- [ ] Build `SearchBar` component — debounced input, triggers query on change
- [ ] Build `FilterPanel` component — inputs/dropdowns for all 8 filterable fields
- [ ] Build `DateRangePicker` component — two datetime inputs wired to `timestampFrom` / `timestampTo`
- [ ] Add regex toggle switch in the filter panel
- [ ] Build `LogsTable` component — displays all log fields, sortable columns
- [ ] Implement pagination controls (previous / next, current page, total count)
- [ ] Wire everything to `GET /logs/search` using TanStack Query (`useLogs` hook)
- [ ] Handle loading, empty, and error states in the UI
- [ ] Proxy `/api` from Vite dev server to `localhost:3000` so CORS is not an issue

---

## M7 — Real-time Feed (Bonus)

**Goal:** New logs appear in the UI automatically as they are ingested, without the user refreshing or re-querying. A live feed panel shows the latest incoming logs in real time via WebSocket.

**What gets validated:** With the UI open, post a log via curl. It appears in the live feed within a second. The existing search and filter panel is unaffected.

**Does not break:** M6 — the search UI is completely independent of the live feed panel. WebSocket connection failing must not crash or degrade the search experience.

### Tasks

- [ ] Install `@nestjs/websockets` and `@nestjs/platform-socket.io`
- [ ] Create `LogsGateway` in `gateway/logs.gateway.ts` — handles `connection` and `disconnect` lifecycle
- [ ] After each successful batch write in `IngestorProcessor`, emit a `log.new` event with the batch payload via the gateway
- [ ] Create `useLogStream` hook in the frontend — opens a socket.io connection to the API
- [ ] Build `RealTimeFeed` component — appends incoming `log.new` events to a capped list (last 50 entries)
- [ ] Add the live feed panel to the UI alongside the existing search panel
- [ ] Handle socket disconnect and reconnect gracefully in the frontend
- [ ] Confirm that disconnecting the WebSocket does not affect `POST /logs` or `GET /logs/search`

---

## M8 — Auth & RBAC (Bonus)

**Goal:** The API is protected by JWT-based auth. Two roles exist: `admin` (ingest + query) and `viewer` (query only). The frontend has a login screen.

**What gets validated:** Calling `POST /logs` without a token returns `401`. A `viewer` token calling `POST /logs` returns `403`. An `admin` token can do everything. A `viewer` token can search but not ingest.

**Does not break:** M1–M7 — guards are additive. All existing functionality works identically once authenticated.

### Tasks

- [ ] Install `@nestjs/passport`, `passport-jwt`, `@nestjs/jwt`
- [ ] Create `AuthModule` with `POST /auth/login` — validates credentials from env vars, returns a signed JWT with `{ sub, role }` payload
- [ ] Create `JwtStrategy` — validates Bearer token on incoming requests
- [ ] Create `RolesGuard` — reads `@Roles()` decorator on route, compares to JWT role claim
- [ ] Apply `@Roles('admin')` guard to `POST /logs`
- [ ] Apply `@Roles('admin', 'viewer')` guard to `GET /logs/search`
- [ ] Seed two users from environment variables: `ADMIN_USER/ADMIN_PASSWORD` and `VIEWER_USER/VIEWER_PASSWORD`
- [ ] Build `LoginScreen` component in the frontend — posts to `/auth/login`, stores JWT in React state (not localStorage)
- [ ] Pass JWT as `Authorization: Bearer` header in all `useLogs` and WebSocket requests
- [ ] Redirect to login screen on `401` responses
- [ ] Test all four cases: no token, expired token, viewer on ingest route, admin on all routes

---

## M9 — Hardening, README & Submission Polish

**Goal:** The system is production-ready for evaluation. README is complete. Edge cases are handled. The evaluator can boot the entire system in one command and run every sample query successfully.

**Does not break:** Everything — this milestone is purely additive polish and documentation.

### Tasks

- [ ] Write `README.md` covering: project overview, system design summary, full feature list, how to run locally, how to run the test script against the ingestor, known issues
- [ ] Add `drizzle.config.ts` with correct config for `drizzle-kit`
- [ ] Add `docker-compose.yml` health checks verification — confirm `api` never starts before dependencies are ready
- [ ] Add graceful shutdown to the NestJS app — drain the BullMQ queue before process exit
- [ ] Add request logging middleware (NestJS built-in `Logger`) so ingestion activity is visible in container logs
- [ ] Confirm all 4 sample queries from the assignment return correct results against a freshly seeded DB
- [ ] Add `.env.example` with all keys and placeholder values
- [ ] Review and clean up all TODO comments in the codebase
- [ ] Final check: `docker-compose down -v && docker-compose up --build` — full clean boot works first time

---

## Progress Tracker

| Milestone | Description | Status |
|---|---|---|
| M0 | Project skeleton & infrastructure | Not started |
| M1 | Log ingestion — synchronous | Not started |
| M2 | Async write pipeline (BullMQ) | Not started |
| M3 | Elasticsearch indexing | Not started |
| M4 | Query API — search & filters | Not started |
| M5 | Regex & advanced search (bonus) | Not started |
| M6 | Query interface UI | Not started |
| M7 | Real-time feed (bonus) | Not started |
| M8 | Auth & RBAC (bonus) | Not started |
| M9 | Hardening & submission polish | Not started |