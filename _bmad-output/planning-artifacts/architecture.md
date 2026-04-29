---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 8
status: 'complete'
completedAt: '2026-04-29'
inputDocuments:
  - '_bmad-output/planning-artifacts/PRD.md'
  - '_bmad-output/planning-artifacts/ux-design-specification.md'
  - '_bmad-output/planning-artifacts/additional-tech-req.md'
workflowType: 'architecture'
project_name: 'Todo App'
user_name: 'Luknear'
date: '2026-04-29'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements (10 total):**

| FR | Capability | Architectural Implication |
|---|---|---|
| FR-001 | Create todo | Write endpoint; optimistic UI update |
| FR-002 | View todo list | Read endpoint; ordered by creation time (newest first) |
| FR-003 | Complete todo | Patch endpoint; ≤200ms UI response post-API |
| FR-004 | Delete todo | Delete endpoint; immediate UI removal |
| FR-005 | Visual completion distinction | Frontend state → CSS (strikethrough + opacity) |
| FR-006 | Empty state | Frontend conditional render |
| FR-007 | Loading state | Async operation handling pattern in UI layer |
| FR-008 | Error state | Error boundary / error state pattern; list must not corrupt |
| FR-009 | Responsive interface | 320px–1440px; desktop-first layout |
| FR-010 | Cross-session persistence | **Key architectural decision: storage strategy** |

**Non-Functional Requirements:**

- **NFR-001 (API ≤300ms p95):** Constrains backend runtime choice and data access patterns
- **NFR-002 (LCP ≤1500ms):** Constrains frontend bundle size and initial render strategy
- **NFR-003 (UI ≤200ms):** Requires optimistic updates or a fast API; no spinner-on-every-action patterns
- **NFR-004 (Error recovery):** Error handling must preserve list state; no full remounts on failure
- **NFR-005 (Auth extensibility):** Data model must include a user identity seam; API must be versioned or contract-stable
- **NFR-006 (WCAG 2.1 AA):** Radix UI primitives are specified in UX spec to fulfil this; architecture must not override or bypass them

**Scale & Complexity:**

- Primary domain: Full-stack web application
- Complexity level: Low (single user, flat data model, no real-time, no auth in V1)
- Estimated architectural components: Frontend SPA, REST API backend, persistent database, Docker Compose orchestration

### Technical Constraints & Dependencies

- **Radix UI + Tailwind CSS** are committed by the UX specification — frontend framework must support Radix UI (React native; Vue via Radix Vue)
- **Docker Compose** is required — all components must containerise with multi-stage builds, non-root users, and health checks
- **Test infrastructure** must be Docker-compatible: Vitest/Jest for unit/integration, Playwright for E2E
- **NFR-005 extensibility:** API contract and data model must accommodate a `user_id` field without breaking changes when auth is introduced

### Cross-Cutting Concerns Identified

1. **Persistence strategy:** The single largest open architectural decision — localStorage only vs. full-stack (API + database). Additional tech requirements strongly imply full-stack.
2. **API contract design:** Must be stable and auth-extensible from day one (NFR-005)
3. **Optimistic UI pattern:** Required to meet ≤200ms UI responsiveness (NFR-003) without sacrificing error recovery (NFR-004)
4. **WCAG 2.1 AA compliance:** Foundational to component and interaction design — Radix UI is the specified mechanism
5. **Container orchestration:** All runtime services must be Docker Compose managed with health checks and environment variable configuration

## Starter Template Evaluation

### Primary Technology Domain

Full-stack web application — separate **Frontend SPA** and **Python REST API backend** containers, orchestrated by Docker Compose.

### Technical Preferences Established

| Concern | Decision | Rationale |
|---|---|---|
| Frontend framework | **React** | Native Radix UI support (committed by UX spec); strongest ecosystem |
| Frontend language | **TypeScript** | Type safety; AI agent implementation consistency |
| Frontend build tool | **Vite (react-ts)** | Fastest dev experience for React + TS; minimal opinions; meets LCP NFR |
| Backend language | **Python** | User preference |
| Backend framework | **FastAPI** | Fastest Python REST framework; async-native; auto-generates OpenAPI docs; Pydantic validation |
| Database | **SQLite** | Zero infrastructure; single file; right-sized for V1 single-user; extensible to PostgreSQL for multi-user |
| ORM / DB access | **SQLAlchemy (async)** + **aiosqlite** | Async-native; clean migration path to PostgreSQL for NFR-005 |
| Container runtime | **Docker Compose** | Per additional tech requirements |
| Testing | **Vitest** (frontend) + **pytest** + **httpx** (backend) + **Playwright** (E2E) | Per additional tech requirements |

### Starter Options Considered

**Frontend options evaluated:**
- `create-react-app` — deprecated; rejected
- `Next.js` — SSR overhead unjustified for a single-user SPA; adds routing complexity without benefit
- **`npm create vite@latest` (react-ts)** ✅ — minimal, fast, full TS support, no opinions on styling or state

**Backend options evaluated:**
- `Flask` — synchronous by default; less ergonomic for async; no built-in validation
- `Django REST Framework` — heavyweight for a 4-endpoint API
- **`FastAPI` (v0.136.1)** ✅ — async-native, Pydantic validation, auto OpenAPI docs, excellent pytest/httpx test support, Docker-friendly

**Database options evaluated:**
- PostgreSQL — excellent but requires a third Docker container for V1 single-user; overengineered
- **SQLite** ✅ — zero-infrastructure, file-based, works inside the backend container volume, clean migration path to PostgreSQL

### Selected Starters

#### Frontend — Vite React TypeScript

**Initialization Command:**

```bash
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
```

**Architectural Decisions Provided:**

- **Language:** TypeScript strict mode via `tsconfig.json`
- **Build tooling:** Vite with Rolldown bundler; `npm run dev` (HMR), `npm run build` (production), `npm run preview`
- **Module system:** ESModules throughout
- **Code organisation:** `src/` — components, hooks, services; flat-by-feature encouraged
- **Testing:** Add Vitest (`npm install -D vitest @testing-library/react`)
- **Styling:** Add Tailwind CSS + Radix UI post-scaffold (not included in template — deliberate)

#### Backend — FastAPI + SQLite

**Initialization (manual — no scaffold needed for a 4-endpoint API):**

```bash
# In backend/ directory
pip install "fastapi[standard]" sqlalchemy aiosqlite pytest httpx
# Project structure created manually per architecture spec
```

**Architectural Decisions Provided:**

- **Language:** Python 3.12+
- **Server:** Uvicorn (included in `fastapi[standard]`)
- **Validation:** Pydantic v2 (included in FastAPI)
- **API docs:** Auto-generated Swagger UI at `/docs`, ReDoc at `/redoc`
- **Testing:** pytest + httpx TestClient (async-compatible)
- **Config:** `pydantic-settings` for environment variable management

### Project Structure

```
/
├── frontend/               # Vite React TS SPA
│   ├── src/
│   │   ├── components/     # Radix UI + Tailwind components
│   │   ├── hooks/          # Custom React hooks
│   │   ├── services/       # API client (fetch wrapper)
│   │   └── types/          # Shared TypeScript types
│   ├── vite.config.ts
│   └── package.json
├── backend/                # FastAPI Python API
│   ├── app/
│   │   ├── main.py         # FastAPI app entry
│   │   ├── routers/        # Route handlers
│   │   ├── models/         # SQLAlchemy ORM models
│   │   ├── schemas/        # Pydantic request/response schemas
│   │   └── database.py     # DB connection + session management
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── e2e/                    # Playwright E2E tests
└── docker-compose.yml
```

**Note:** Project initialization (Vite scaffold + FastAPI structure) should be the first implementation story.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- Data model schema with auth extensibility seam
- Database migration strategy (Alembic)
- API URL structure
- CORS policy
- Frontend state management approach

**Deferred Decisions (Post-V1):**
- Authentication & authorization (NFR-005 seam in place)
- Rate limiting
- CI/CD pipeline
- Monitoring and logging

---

### Data Architecture

**Todo Data Model:**

| Field | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PRIMARY KEY | Globally unique; stable across auth migration |
| `text` | TEXT | NOT NULL, MAX 4000 chars | Task description |
| `completed` | BOOLEAN | DEFAULT FALSE | Completion state |
| `created_at` | DATETIME | DEFAULT now() | List ordering (FR-002: newest first) |
| `user_id` | TEXT | NULLABLE | NFR-005 auth seam; NULL in V1; populated in multi-user |

*Rationale for UUID over auto-increment:* API contract remains stable when multi-user auth is introduced — no integer collision risk across user-scoped queries.

**Validation:**
- `text` max length: **4000 characters** — enforced at Pydantic schema level on POST/PATCH
- `text` min length: 1 character — blank todos rejected

**Migration Strategy: Alembic**
- Alembic manages schema version history from day one
- `alembic init` at project setup; all schema changes via migration scripts
- Enables clean future migration to PostgreSQL and addition of `user_id` constraint without destructive changes
- `alembic upgrade head` runs on container startup

---

### Authentication & Security

**V1: No authentication** (per PRD — single user, no accounts)

**CORS Policy: Restrictive**
- Allowed origins configured via `CORS_ORIGINS` environment variable (e.g. `http://localhost:5173` in dev, frontend URL in production)
- FastAPI `CORSMiddleware` with explicit origin allowlist — no wildcard `*`
- Allowed methods: `GET, POST, PATCH, DELETE`
- Allowed headers: `Content-Type`

**Auth Extensibility Seam (NFR-005):**
- `user_id` column on `Todo` model is in place but nullable
- All queries in V1 are unscoped (no `WHERE user_id = ?`)
- Adding auth in V2 requires: populate `user_id` on create, add `WHERE user_id = current_user` to all queries — no API contract breaking changes

**Input Validation:**
- All request bodies validated by Pydantic schemas (FastAPI built-in)
- Text max 4000 chars enforced at schema layer, not DB layer only
- UUID path parameters validated automatically by FastAPI

---

### API & Communication Patterns

**URL Structure: Unversioned**

```
GET    /todos          → list all todos (ordered created_at DESC)
POST   /todos          → create todo
PATCH  /todos/{id}     → update todo (toggle complete or edit text)
DELETE /todos/{id}     → delete todo
GET    /health         → health check
```

**Error Response Format: FastAPI Default**

```json
{ "detail": "string" }
```
FastAPI's built-in 422 Unprocessable Entity responses cover validation errors with field-level detail. Custom error codes deferred to V2.

**Optimistic UI Pattern (required for NFR-003 ≤200ms):**
- Frontend updates local state immediately on user action (create / complete / delete)
- API call fires concurrently
- On API success: no UI change needed (already updated)
- On API failure: roll back local state + display error message (FR-008 / NFR-004)
- Implemented via TanStack Query's `onMutate` / `onError` / `onSettled` mutation lifecycle

---

### Frontend Architecture

**State Management: TanStack Query**

- Manages all server state (todo list) — fetching, caching, synchronisation
- `useQuery` for todo list — auto-refetch on window focus disabled (not needed for single-user)
- `useMutation` for create / complete / delete with optimistic update hooks:
  - `onMutate`: update QueryClient cache immediately
  - `onError`: rollback cache to previous state + surface error
  - `onSettled`: invalidate `todos` query to confirm server state
- No additional global state library needed — React `useState` for UI-only state (input field value, ephemeral deletion copy visibility)

**Component Architecture:**

```
App
└── TodoApp
    ├── TodoInput        ← Persistent input (always-visible, auto-focused)
    ├── TodoList
    │   ├── EmptyState   ← FR-006
    │   ├── LoadingState ← FR-007
    │   ├── ErrorState   ← FR-008
    │   └── TodoItem[]
    │       ├── Radix Checkbox  ← FR-003/FR-005, WCAG-compliant
    │       ├── TodoText
    │       └── DeleteAffordance + EphemeralCopy
    └── QueryClientProvider (TanStack Query root)
```

**API Client:**
- Typed fetch wrapper in `src/services/api.ts`
- Base URL from `VITE_API_URL` environment variable
- All responses typed via shared TypeScript interfaces in `src/types/todo.ts`

---

### Infrastructure & Deployment

**Docker Compose Services:**

| Service | Image | Port | Notes |
|---|---|---|---|
| `frontend` | Nginx (multi-stage Vite build) | 3000 | Serves static SPA build |
| `backend` | Python 3.12-slim | 8000 | Uvicorn; non-root user |
| SQLite | — | — | File volume mounted on `backend` container |

**Health Checks:**
- `GET /health` on backend → `{"status": "ok"}` — used by Docker Compose `healthcheck`
- Frontend: Nginx HTTP 200 on `/`

**Environment Variables:**

| Variable | Service | Example |
|---|---|---|
| `DATABASE_URL` | backend | `sqlite+aiosqlite:///./todos.db` |
| `CORS_ORIGINS` | backend | `http://localhost:5173` |
| `VITE_API_URL` | frontend (build-time) | `http://localhost:8000` |

**Volume:**
- `todos_data:/app/data` — SQLite database file persisted across container restarts

### Decision Impact Analysis

**Implementation Sequence:**
1. Backend: project structure, SQLAlchemy model, Alembic init + initial migration
2. Backend: FastAPI app, CRUD endpoints, Pydantic schemas, CORS middleware
3. Backend: `/health` endpoint, Dockerfile, Docker Compose
4. Frontend: Vite scaffold, Tailwind + Radix UI install, design token config
5. Frontend: TanStack Query setup, API service, component tree
6. E2E: Playwright test suite covering all user journeys

**Cross-Component Dependencies:**
- Frontend `VITE_API_URL` must match backend service host/port in Docker Compose
- Alembic `DATABASE_URL` and FastAPI runtime `DATABASE_URL` must match
- CORS `CORS_ORIGINS` must include the frontend's served origin
- TanStack Query cache key (`["todos"]`) must be consistent across all mutations

## Implementation Patterns & Consistency Rules

### Naming Patterns

**Database (SQLAlchemy / SQLite) — snake_case throughout:**

| Element | Convention | Example |
|---|---|---|
| Table names | snake_case, plural | `todos` |
| Column names | snake_case | `user_id`, `created_at` |
| SQLAlchemy model class | PascalCase | `Todo` |
| Primary key | `id` (UUID) | `id: Mapped[UUID]` |
| Foreign key columns | `{entity}_id` | `user_id` |
| Alembic migration files | `{revision}_{slug}.py` | `0001_create_todos_table.py` |

**API JSON fields — camelCase:**
- All JSON request and response fields use **camelCase** (e.g. `createdAt`, `userId`)
- Pydantic schemas use `model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)` on all schemas that serialise to/from the API
- Internal Python variables and SQLAlchemy columns remain `snake_case` — only the JSON wire format is camelCase

**Code naming:**

| Element | Frontend (TS) | Backend (Python) |
|---|---|---|
| Components | PascalCase | — |
| Component files | `PascalCase.tsx` | — |
| Hook / util files | `camelCase.ts` | `snake_case.py` |
| Functions / methods | camelCase | snake_case |
| Variables | camelCase | snake_case |
| Constants | UPPER_SNAKE_CASE | UPPER_SNAKE_CASE |
| Types / interfaces | PascalCase (no `I` prefix) | Pydantic PascalCase |

### Structure Patterns

**Test placement:**
- Frontend: co-located `*.test.tsx` next to component (`TodoItem.test.tsx` beside `TodoItem.tsx`)
- Backend: separate `tests/` directory at backend root (`tests/test_todos.py`)
- E2E: `e2e/` at project root (`e2e/todo-journeys.spec.ts`)

**Import order (enforced by linter/formatter):**
1. External libraries
2. Internal absolute imports (`@/components/...`)
3. Relative imports (`./TodoItem`)

### Format Patterns

**API response format — direct (no wrapper envelope):**

```
GET  /todos         → 200  [ { "id": "...", "text": "...", "completed": false, "createdAt": "..." } ]
POST /todos         → 201  { "id": "...", "text": "...", "completed": false, "createdAt": "..." }
PATCH /todos/{id}   → 200  { "id": "...", "text": "...", "completed": true,  "createdAt": "..." }
DELETE /todos/{id}  → 204  (empty body)
Error               → { "detail": "string" }  (FastAPI default)
```

**HTTP status codes:**

| Operation | Success Code |
|---|---|
| GET list | 200 |
| POST create | 201 |
| PATCH update | 200 |
| DELETE | 204 |
| Not found | 404 |
| Validation error | 422 (FastAPI automatic) |

**Date/time:** ISO 8601 strings — `"2026-04-29T17:03:29Z"` (Pydantic default).
**UUID:** Lowercase hyphenated string — `"550e8400-e29b-41d4-a716-446655440000"`.

### State Management Patterns (TanStack Query)

**Query keys — always an array:**

```typescript
["todos"]       // full list
["todos", id]   // single item (future use)
```

**All mutations follow this shape:**

```typescript
useMutation({
  mutationFn: apiFn,
  onMutate: async (variables) => {
    await queryClient.cancelQueries({ queryKey: ["todos"] });
    const previous = queryClient.getQueryData(["todos"]);
    queryClient.setQueryData(["todos"], optimisticUpdate);
    return { previous };
  },
  onError: (_err, _vars, context) => {
    queryClient.setQueryData(["todos"], context?.previous);
    // surface error to UI
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ["todos"] });
  },
})
```

`refetchOnWindowFocus` disabled globally in `QueryClient` config.

### Error Handling Patterns

**Backend:**
- Raise `HTTPException` — never return error objects with 2xx status
- Pydantic validation errors are automatic (422) — do not duplicate
- Database exceptions caught at router level → 500 with generic message (no stack traces in responses)

**Frontend:**
- API errors handled in TanStack Query `onError` — rollback + surface to `ErrorState` component
- Error state never clears existing todo list
- `console.error` with context in dev; no `console.log` in production code

### Process Patterns

**Loading states:**
- `isLoading` (initial fetch) → render `LoadingState` component
- `isFetching` (background sync) → silent, no UI change
- `isPending` on mutation → disable triggering control only (not entire list)

**Optimistic create ID:** `crypto.randomUUID()` used as temporary ID; replaced by server UUID on `onSettled` invalidation.

**Environment variables:**
- Backend: via `pydantic-settings` `Settings` class only — never `os.environ.get()` in route handlers
- Frontend: via `import.meta.env.VITE_*` — never hardcoded URLs

### Enforcement — All AI Agents MUST

- Use `snake_case` for all Python identifiers and file names
- Use `PascalCase` for React components and their file names
- Use `camelCase` for all JSON API fields (via Pydantic `alias_generator=to_camel`)
- Use `["todos"]` as the TanStack Query cache key — no variations
- Return `204 No Content` (empty body) for DELETE — never `{"message": "deleted"}`
- Raise `HTTPException` in FastAPI — never `return {"error": ...}`
- Run migrations via `alembic upgrade head` — never call `Base.metadata.create_all()` in production code
- Mount SQLite at path from `DATABASE_URL` env var — never a hardcoded file path

## Project Structure & Boundaries

### Complete Project Directory Structure

```
todo-app/
├── docker-compose.yml
├── docker-compose.override.yml        # dev overrides (bind mounts, hot reload)
├── .env.example                       # template for all required env vars
├── .gitignore
├── README.md
│
├── frontend/                          # Vite React TypeScript SPA
│   ├── Dockerfile                     # multi-stage: build → nginx serve
│   ├── nginx.conf                     # SPA routing config (all routes → index.html)
│   ├── package.json
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts             # design tokens: parchment, stone, ink, moss
│   ├── postcss.config.js
│   ├── .env.example                   # VITE_API_URL
│   ├── index.html
│   └── src/
│       ├── main.tsx                   # React root + QueryClientProvider mount
│       ├── App.tsx                    # top-level layout
│       ├── queryClient.ts             # TanStack QueryClient config (refetchOnWindowFocus: false)
│       ├── types/
│       │   └── todo.ts                # Todo interface matching API camelCase shape
│       ├── services/
│       │   └── api.ts                 # typed fetch wrapper; base URL from VITE_API_URL
│       ├── hooks/
│       │   ├── useTodos.ts            # useQuery for GET /todos
│       │   ├── useCreateTodo.ts       # useMutation + optimistic create
│       │   ├── useUpdateTodo.ts       # useMutation + optimistic complete toggle
│       │   └── useDeleteTodo.ts       # useMutation + optimistic delete
│       └── components/
│           ├── TodoApp.tsx            # root component; orchestrates Input + List
│           ├── TodoInput/
│           │   ├── TodoInput.tsx      # auto-focused persistent input; Shift+Enter support
│           │   └── TodoInput.test.tsx
│           ├── TodoList/
│           │   ├── TodoList.tsx       # renders EmptyState | LoadingState | ErrorState | items
│           │   ├── TodoList.test.tsx
│           │   ├── EmptyState.tsx     # FR-006: "The grove is quiet. Plant the first seed."
│           │   ├── LoadingState.tsx   # FR-007: shown only on initial fetch (isLoading)
│           │   └── ErrorState.tsx     # FR-008: inline error; does not clear list
│           └── TodoItem/
│               ├── TodoItem.tsx       # card; Radix Checkbox; delete affordance; ephemeral copy
│               └── TodoItem.test.tsx
│
├── backend/                           # FastAPI Python REST API
│   ├── Dockerfile                     # python:3.12-slim; non-root user; uvicorn
│   ├── requirements.txt               # fastapi[standard] sqlalchemy aiosqlite alembic pydantic-settings
│   ├── requirements-dev.txt           # pytest httpx pytest-asyncio
│   ├── alembic.ini
│   ├── .env.example                   # DATABASE_URL, CORS_ORIGINS
│   ├── alembic/
│   │   ├── env.py                     # async-aware alembic env
│   │   └── versions/
│   │       └── 0001_create_todos_table.py
│   ├── app/
│   │   ├── main.py                    # FastAPI app; mounts router; CORS; lifespan (alembic upgrade head)
│   │   ├── config.py                  # pydantic-settings Settings class (DATABASE_URL, CORS_ORIGINS)
│   │   ├── database.py                # async engine + AsyncSession factory; get_db dependency
│   │   ├── models/
│   │   │   └── todo.py                # SQLAlchemy Todo ORM model (id UUID, text, completed, created_at, user_id)
│   │   ├── schemas/
│   │   │   └── todo.py                # Pydantic TodoCreate, TodoUpdate, TodoResponse (alias_generator=to_camel)
│   │   └── routers/
│   │       ├── todos.py               # GET/POST /todos; PATCH/DELETE /todos/{id}
│   │       └── health.py              # GET /health → {"status": "ok"}
│   └── tests/
│       ├── conftest.py                # async test client; in-memory SQLite test DB
│       ├── test_todos.py              # CRUD endpoint integration tests
│       └── test_health.py
│
└── e2e/                               # Playwright end-to-end tests
    ├── package.json                   # playwright + @playwright/test
    ├── playwright.config.ts           # baseURL, browser matrix (Chrome, Firefox, Safari, Edge)
    └── tests/
        ├── todo-create.spec.ts        # Journey 1: first-time task creation
        ├── todo-manage.spec.ts        # Journey 2: complete + delete
        └── todo-persistence.spec.ts   # Journey 3: cross-session persistence
```

### Architectural Boundaries

**API Boundary — Frontend ↔ Backend:**

```
Frontend (port 3000)  →  [VITE_API_URL]  →  Backend (port 8000)
                                              ├── GET    /todos
                                              ├── POST   /todos
                                              ├── PATCH  /todos/{id}
                                              ├── DELETE /todos/{id}
                                              └── GET    /health
```

All cross-origin requests gated by FastAPI `CORSMiddleware` with `CORS_ORIGINS` allowlist.

**Data Boundary — API ↔ Database:**

```
FastAPI Router  →  get_db() dependency  →  AsyncSession  →  SQLAlchemy Todo model  →  SQLite file
                                                                                        (todos_data volume)
```

All DB access flows through the `get_db` dependency — no raw SQL, no direct engine calls in route handlers.

**Component Boundary — UI State:**

```
TanStack QueryClient (["todos"] cache)
    ↑ invalidate / rollback
    ├── useTodos        → read
    ├── useCreateTodo   → optimistic write
    ├── useUpdateTodo   → optimistic write
    └── useDeleteTodo   → optimistic write
                            ↓
                        src/services/api.ts  (single fetch boundary)
```

React `useState` used only for local UI state (input field value, ephemeral copy visibility). No server state in `useState`.

### Requirements to Structure Mapping

| FR | Location |
|---|---|
| FR-001 Create todo | `useCreateTodo.ts` → `api.ts` POST `/todos` → `routers/todos.py` |
| FR-002 View list | `useTodos.ts` → `api.ts` GET `/todos` → `routers/todos.py` |
| FR-003 Complete todo | `useUpdateTodo.ts` → `api.ts` PATCH `/todos/{id}` → `routers/todos.py` |
| FR-004 Delete todo | `useDeleteTodo.ts` → `api.ts` DELETE `/todos/{id}` → `routers/todos.py` |
| FR-005 Visual distinction | `TodoItem.tsx` CSS (strikethrough + opacity, Radix Checkbox) |
| FR-006 Empty state | `EmptyState.tsx` (rendered by `TodoList.tsx` when list is empty) |
| FR-007 Loading state | `LoadingState.tsx` (rendered on `isLoading` from `useTodos`) |
| FR-008 Error state | `ErrorState.tsx` + TanStack Query `onError` rollback |
| FR-009 Responsive | `tailwind.config.ts` breakpoints; all components mobile-responsive |
| FR-010 Persistence | `database.py` + `todos_data` Docker volume + `alembic/versions/` |

**Cross-cutting concerns:**

| Concern | Location |
|---|---|
| WCAG 2.1 AA | Radix UI Checkbox in `TodoItem.tsx`; focus ring in `tailwind.config.ts` |
| NFR-005 auth seam | `user_id` in `models/todo.py`; nullable in `0001_create_todos_table.py` |
| NFR-003 ≤200ms UI | `onMutate` in all mutation hooks; pattern in `queryClient.ts` |
| Error recovery | `onError` rollback in all mutation hooks |
| CORS | `app/main.py` `CORSMiddleware`; config via `app/config.py` |
| Health check | `routers/health.py`; Docker Compose `healthcheck` directive |

### Data Flow

**Create todo (happy path):**

```
TodoInput (Enter) → useCreateTodo.onMutate (cache update) → api.ts POST /todos
  → FastAPI router → Pydantic validate → AsyncSession insert → SQLite
  → 201 response → onSettled invalidates ["todos"] → useTodos refetches
```

**Create todo (error path):**

```
api.ts POST /todos → network/server error
  → useCreateTodo.onError → cache rolled back to previous state
  → ErrorState renders inline message → list unchanged
```

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**
- React + Radix UI + Tailwind: fully compatible, Radix UI is native React
- FastAPI + SQLAlchemy async + aiosqlite: all async-native, no threading conflicts
- Alembic + SQLAlchemy: designed to work together; same `DATABASE_URL`
- TanStack Query + Vite + TypeScript: no conflicts
- Pydantic `to_camel` alias generator: standard Pydantic v2 pattern, no version conflicts

**Pattern Consistency:**
- `camelCase` JSON ↔ Pydantic `alias_generator=to_camel` decision is consistent through schemas → API → TypeScript types
- `snake_case` Python ↔ SQLAlchemy column names consistent throughout
- TanStack Query optimistic pattern in patterns section matches component tree in structure section
- `["todos"]` cache key referenced consistently in patterns and hooks

**Structure Alignment:**
- Every hook in `hooks/` corresponds directly to a mutation pattern defined in implementation patterns
- Every component in `components/` maps to a specific FR in the requirements mapping
- `get_db` dependency pattern from decisions is reflected in `database.py`

### Requirements Coverage Validation ✅

**Functional Requirements — all 10 covered:**

| FR | Status | Evidence |
|---|---|---|
| FR-001 Create | ✅ | `useCreateTodo` + POST `/todos` + `routers/todos.py` |
| FR-002 View list | ✅ | `useTodos` + GET `/todos` ordered `created_at DESC` |
| FR-003 Complete | ✅ | `useUpdateTodo` + PATCH `/todos/{id}` + ≤200ms via `onMutate` |
| FR-004 Delete | ✅ | `useDeleteTodo` + DELETE `/todos/{id}` + 204 response |
| FR-005 Visual distinction | ✅ | Radix Checkbox + CSS strikethrough/opacity in `TodoItem.tsx` |
| FR-006 Empty state | ✅ | `EmptyState.tsx` in `TodoList.tsx` |
| FR-007 Loading state | ✅ | `LoadingState.tsx` on `isLoading` (initial fetch only) |
| FR-008 Error state | ✅ | `ErrorState.tsx` + `onError` rollback — list preserved |
| FR-009 Responsive | ✅ | Tailwind breakpoints; `tailwind.config.ts` 320px–1440px |
| FR-010 Persistence | ✅ | SQLite + `todos_data` Docker volume + Alembic migrations |

**Non-Functional Requirements — all 6 addressed:**

| NFR | Status | Mechanism |
|---|---|---|
| NFR-001 API ≤300ms p95 | ✅ | FastAPI + async SQLAlchemy; SQLite single-file reads sub-millisecond at this data size |
| NFR-002 LCP ≤1500ms | ✅ | Vite production build (Rolldown, tree-shaken); Nginx static serving; no SSR overhead |
| NFR-003 UI ≤200ms | ✅ | `onMutate` optimistic updates — UI changes before API responds |
| NFR-004 Error recovery | ✅ | `onError` cache rollback; `ErrorState` inline; list never clears |
| NFR-005 Auth extensibility | ✅ | `user_id` nullable column in model + migration; unscoped queries in V1 |
| NFR-006 WCAG 2.1 AA | ✅ | Radix UI Checkbox (ARIA, focus management); contrast ratios in `tailwind.config.ts`; dual completion cue |

### Implementation Readiness Validation ✅

**Decision Completeness:** All technology versions verified (FastAPI 0.136.1, Vite via `create vite@latest`, Python 3.12+); all critical decisions have rationale documented.

**Structure Completeness:** Every file in the project tree has a clear purpose annotation. No placeholders or TBD entries.

**Pattern Completeness:** 8 mandatory enforcement rules cover the highest-risk conflict points. All mutation hooks follow the identical `onMutate/onError/onSettled` shape.

### Gap Analysis Results

**Critical Gaps:** None.

**Important Gaps (non-blocking):**
1. `docker-compose.override.yml` contents not specified — the dev override pattern (bind mounts for hot reload) is referenced in the tree but not detailed. Implementation agents will define this.
2. `nginx.conf` SPA routing rule (`try_files $uri /index.html`) implied but not written out.
3. Playwright mobile viewport config — PRD specifies Safari iOS 16+ and Chrome Android 12+; mobile device emulation in `playwright.config.ts` not yet specified.

**Nice-to-Have:**
- `conftest.py` fixture pattern for in-memory SQLite test DB could be pre-specified to ensure all backend tests use identical setup.

### Architecture Completeness Checklist

**Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed
- [x] Technical constraints identified
- [x] Cross-cutting concerns mapped

**Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined
- [x] Performance considerations addressed

**Implementation Patterns**
- [x] Naming conventions established
- [x] Structure patterns defined
- [x] Communication patterns specified
- [x] Process patterns documented

**Project Structure**
- [x] Complete directory structure defined
- [x] Component boundaries established
- [x] Integration points mapped
- [x] Requirements to structure mapping complete

### Architecture Readiness Assessment

**Overall Status: READY FOR IMPLEMENTATION** — All 16 checklist items confirmed; no critical gaps.

**Confidence Level: High**

**Key Strengths:**
- Every FR and NFR has a traceable architectural mechanism
- Optimistic UI pattern fully specified end-to-end — the most complex NFR is explicitly handled
- Auth extensibility seam (`user_id`) baked in from day one with zero V1 overhead
- Enforcement rules are concrete and unambiguous for AI agents
- Project tree is file-level specific — agents have no structural decisions to make

**Areas for Future Enhancement:**
- Introduce Alembic migration for `user_id NOT NULL` + auth when V2 begins
- Migrate SQLite → PostgreSQL (third Docker Compose service) for multi-user
- Add rate limiting middleware to FastAPI when moving beyond single-user
- Add `refetchInterval` to `useTodos` if real-time multi-device sync is needed

### Implementation Handoff

**AI Agent Guidelines:**
- Follow all architectural decisions exactly as documented
- Use implementation patterns consistently across all components
- Respect project structure and boundaries
- Refer to this document for all architectural questions

**First Implementation Priority:**

```bash
# Step 1 — Frontend scaffold
npm create vite@latest frontend -- --template react-ts

# Step 2 — Backend structure
mkdir -p backend/app/{models,schemas,routers} backend/tests backend/alembic/versions
```
