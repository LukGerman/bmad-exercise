---
stepsCompleted: [1, 2, 3, 4]
status: 'complete'
completedAt: '2026-04-29'
inputDocuments:
  - '_bmad-output/planning-artifacts/PRD.md'
  - '_bmad-output/planning-artifacts/architecture.md'
  - '_bmad-output/planning-artifacts/ux-design-specification.md'
---

# Todo App - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for the Todo App, decomposing the requirements from the PRD, UX Design Specification, and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

FR-001: Users can create a todo item with a text description. Todo appears in the list immediately after submission without page reload, with description, active status, and creation timestamp visible.

FR-002: Users can view all their todo items in a list. List renders all persisted todos on page load, ordered by creation time (newest first).

FR-003: Users can mark a todo item as complete. Completed todo displays with strikethrough text within 200ms of user action; completion status persists on page reload.

FR-004: Users can delete a todo item. Todo is removed from the list immediately after deletion without page reload; deletion persists on page reload.

FR-005: Completed todos are visually distinguishable from active todos. Completed todos display with strikethrough text and opacity ≤60%; distinction does not rely on color as the sole differentiator.

FR-006: The interface displays an empty state when no todos exist. A descriptive empty state message is shown when the todo list contains zero items.

FR-007: The interface displays a loading state during data fetch. A loading indicator is shown for any operation taking ≥200ms to complete.

FR-008: The interface displays an error state when an operation fails. A user-readable error message is shown for any failed create, complete, or delete operation; the existing list is not cleared or corrupted on error.

FR-009: The interface is usable on desktop and mobile viewports. All CRUD operations are accessible and functional at viewport widths between 320px and 1440px.

FR-010: Todo data persists across browser sessions. All todo items and their completion states are retrievable after browser tab close and reopen within the same browser profile.

### NonFunctional Requirements

NFR-001: API response time — The system shall respond to all CRUD API requests in ≤300ms at p95, measured by application-level timing logs under normal load (single user, standard broadband connection).

NFR-002: Page load performance — The application shall achieve LCP ≤1,500ms, measured by Lighthouse audit in a production-equivalent environment on a standard broadband connection.

NFR-003: UI responsiveness — All user-initiated state changes (create, complete, delete) shall be reflected in the UI within 200ms of the API response, measured by end-to-end test timing.

NFR-004: Error recovery — The application shall display a user-readable error message and maintain existing list state for any API failure, with no loss of previously persisted data — verified by integration tests covering network failure scenarios.

NFR-005: Extensibility — The data model and API contract shall support the addition of user authentication without requiring breaking changes, verified by architectural review before V1 release.

NFR-006: Accessibility — The interface shall conform to WCAG 2.1 Level AA, verified by automated accessibility audit (axe-core or equivalent) with zero critical violations before V1 release.

### Additional Requirements

- **Starter Template (Epic 1, Story 1):** Frontend initialized via `npm create vite@latest frontend -- --template react-ts`; backend structured manually (no scaffold). This is the first implementation story.
- **Docker Compose containerisation:** Three services — `frontend` (Nginx multi-stage, port 3000), `backend` (python:3.12-slim, port 8000, non-root user), SQLite file volume `todos_data:/app/data`. All services with health checks.
- **Alembic migrations:** `alembic init` at project setup; all schema changes via migration scripts; `alembic upgrade head` on container startup. `Base.metadata.create_all()` is FORBIDDEN in production code.
- **Health check endpoint:** `GET /health → {"status": "ok"}` required for Docker Compose `healthcheck` directive.
- **TanStack Query configuration:** `refetchOnWindowFocus: false` set globally in `QueryClient` config; all mutations follow `onMutate/onError/onSettled` optimistic update pattern.
- **pydantic-settings:** Backend environment variables managed exclusively via `pydantic-settings` `Settings` class — never `os.environ.get()` in route handlers.
- **Input validation:** All request bodies validated by Pydantic schemas; text max 4000 chars, min 1 char; UUID path parameters validated automatically by FastAPI.
- **UUID primary keys:** All todos use UUID (not auto-increment) for API contract stability across future auth migration.
- **Restrictive CORS:** `CORS_ORIGINS` environment variable allowlist; no wildcard `*`; FastAPI `CORSMiddleware`; allowed methods: GET, POST, PATCH, DELETE.
- **Auth extensibility seam:** `user_id` nullable column present in `Todo` model and Alembic migration from day one; all V1 queries are unscoped.
- **Environment variables:** `DATABASE_URL`, `CORS_ORIGINS` (backend); `VITE_API_URL` (frontend build-time).
- **camelCase JSON fields:** All JSON request/response fields use camelCase via Pydantic `model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)` on all schemas.
- **Playwright E2E tests:** Three spec files covering all three user journeys (create, manage, persistence); browser matrix per PRD (Chrome, Firefox, Safari, Edge latest 2 stable).
- **Test infrastructure:** Frontend co-located `*.test.tsx`; backend `tests/` directory; E2E `e2e/` at project root.

### UX Design Requirements

UX-DR1: Implement Tailwind design token system as single source of truth in `tailwind.config.ts` before building any components — full colour palette (parchment `#F5F0E8`, warm stone `#EDE8DF`, pale stone `#D4CEC4`, deep ink `#2C2A25`, faded ink `#7A7469`, dust `#B0A99F`, moss `#5A7A5A`, terracotta `#8B4A3A`, sage mist `#7A9A7A`), 4px spacing scale (4·8·12·16·24·32·48·64px), max-content-width 640px, Lora typeface.

UX-DR2: Implement `TodoInput` (TaskInput) component — always-visible auto-focused textarea (auto-focus on load, no click required); Shift+Enter inserts line break; Enter alone submits; auto-resizing (max ~4 lines before scroll); clears and refocuses after submit; `aria-label="Add a new task"`, `aria-multiline="true"`; mobile visible "Add" button (44px min height, full width); placeholder "What needs doing? Press Enter to add…" (desktop) / "What needs doing?" (mobile); raised input card with subtle shadow; moss focus ring.

UX-DR3: Implement `TodoItem` (TaskCard) component — surface card (`background: var(--surface)`, `border-radius: 8px`, `padding: 12px 14px`); Radix UI Checkbox primitive (circular 18×18px, moss fill on completion); task text display; hover-revealed "remove" text delete affordance (opacity 0→1, terracotta colour, `aria-label="Delete '{task text}'"`, only appears on hover/focus); states: default, hover (border `var(--border)` appears), completed (strikethrough + opacity 0.55), being-deleted (dissolve transition).

UX-DR4: Implement `TodoList` component — `role="list"`, `aria-label="Your tasks"`; handles empty / loading / populated / error states; `aria-busy="true"` during loading; skeleton shimmer loading (shown only when initial fetch >300ms); does not clear existing list on error.

UX-DR5: Implement `EmptyState` component — copy "The grove is quiet. Plant the first seed."; no illustration for V1 — typography carries the moment; centred in list area below input; opacity fade transition out when first TaskCard appears.

UX-DR6: Implement `EphemeralCopy` component — inline where deleted card was; copy "Gone, as all things are."; sage mist (`#7A9A7A`), italic, 0.72rem; CSS opacity transition: 0→1 over 0.2s, hold 1.5s, fade 1→0 over 0.8s; `aria-live="polite"`.

UX-DR7: Implement completion micro-interaction — Radix Checkbox moss fill (150ms ease-out); text strikethrough + opacity fade to 0.55 (200ms ease-out) — all via CSS transitions, no animation library.

UX-DR8: Implement deletion animation — card dissolve/fade-out (250ms ease-in); card hover border reveal (100ms ease); "remove" affordance reveal on hover (150ms ease); EphemeralCopy fade sequence.

UX-DR9: Implement responsive layout — single-column at all widths; 640px max-content-width centred; three Tailwind breakpoints (sm 320px base, md 768px, lg 1024px); mobile: 16px horizontal padding, visible "Add" button, keyboard does NOT auto-open on load; desktop: 24px padding, hover states active, auto-focus enabled; no layout restructuring across breakpoints.

UX-DR10: Implement WCAG 2.1 AA compliance — all colour token pairs ≥ 4.5:1 contrast ratio verified; dual completion cue (strikethrough AND opacity, never colour alone); Tab/Space/Enter keyboard navigation for all journeys; `2px solid var(--moss)` focus ring with 2px offset; all interactive elements ≥ 44×44px tap target; semantic HTML (`<main>`, `<ul>`, `<li>`, `<label>`); `aria-live="polite"` on task list for additions.

UX-DR11: Apply copy tone guidelines — ancient-nature register throughout: "Something went quiet. Try refreshing." (error); "What needs doing?" (placeholder); no exclamation marks, no urgency language, no gamification. All copy per approved list in UX spec.

UX-DR12: Implement skeleton shimmer loading state — 2-3 skeleton cards at task card dimensions; shimmer animation (left-to-right gradient sweep `var(--surface)` → `var(--border)` → `var(--surface)`); shown only when initial fetch takes >300ms; no spinner, no loading text.

### FR Coverage Map

| FR | Epic |
|---|---|
| FR-001 Create todo | Epic 2 |
| FR-002 View todo list | Epic 2 |
| FR-003 Complete todo | Epic 3 |
| FR-004 Delete todo | Epic 3 |
| FR-005 Visual completion distinction | Epic 3 |
| FR-006 Empty state | Epic 4 |
| FR-007 Loading state | Epic 4 |
| FR-008 Error state | Epic 4 |
| FR-009 Responsive interface | Epic 4 |
| FR-010 Cross-session persistence | Epic 2 |

## Epic List

### Epic 1: Project Foundation *(Enabler — no direct user value)*
A running, containerised skeleton that developers and CI can verify is alive. All scaffolding, Docker Compose wiring, environment config, Alembic setup, and health check — no user-facing features yet, but everything needed to build on.
**FRs covered:** None directly — prerequisite for all epics.
**Includes:** Vite react-ts scaffold, FastAPI manual setup, Docker Compose (dev), Alembic init + migration 0001, `GET /health`, `.env.example`, project structure per architecture, Tailwind design token system (`tailwind.config.ts`), Playwright project setup (`playwright.config.ts`, browser matrix, CI config).

### Epic 2: Task Capture & Persistence
A user can open the app, add tasks, and find them waiting on return. The minimum working product — the core capture loop end-to-end.
**FRs covered:** FR-001 (create), FR-002 (view list), FR-010 (cross-session persistence)
**Includes:** Todo ORM model, GET/POST endpoints, Pydantic schemas, CORS, TanStack Query setup, `TodoInput`, `TodoList`, `TodoItem` (basic), `useTodos` + `useCreateTodo` hooks, API service, frontend wired to backend.

### Epic 3: Full Task Lifecycle
A user can mark tasks complete and delete them — with the full ancient-nature micro-interaction experience. Extends the working product with the complete lifecycle and its UX polish.
**FRs covered:** FR-003 (complete), FR-004 (delete), FR-005 (visual distinction)
**Includes:** PATCH + DELETE endpoints, `useUpdateTodo` + `useDeleteTodo` hooks, Radix Checkbox, completion animation (strikethrough + opacity fade), deletion dissolve, `EphemeralCopy` ("Gone, as all things are.").

### Epic 4: Resilient & Polished Experience
The app works beautifully across all devices, in all states, for all users. All remaining UI states, responsiveness, WCAG AA accessibility audit, and the full E2E test suite.
**FRs covered:** FR-006 (empty state), FR-007 (loading state), FR-008 (error state), FR-009 (responsive interface)
**Includes:** `EmptyState`, skeleton shimmer `LoadingState`, `ErrorState` with list preservation, responsive layout (320px–1440px), WCAG 2.1 AA audit (axe-core), Playwright E2E test suite covering all three user journeys.

### Epic 5: Quality Assurance Activities *(Technical — no direct user feature)*
Ensure the Todo App meets quality, performance, accessibility, and security standards through targeted QA activities before V1 release.
**FRs covered:** NFR-001–NFR-006 verification, cross-cutting quality gates.
**Includes:** Test coverage analysis (≥70% frontend + backend), performance profiling (LCP ≤1500ms, API p95 ≤300ms), accessibility audit, AI-assisted security review (OWASP Top 10).

## Epic 1: Project Foundation

A running, containerised skeleton that developers and CI can verify is alive. All scaffolding, Docker Compose wiring, environment config, Alembic setup, and health check — no user-facing features yet, but everything needed to build on.

### Story 1.1: Project Scaffolding

As a developer,
I want the complete project directory structure initialised with the correct scaffolding tools,
So that all future stories have a consistent, agreed-upon foundation to build into.

**Acceptance Criteria:**

**Given** the repository is freshly cloned
**When** the developer runs `npm create vite@latest frontend -- --template react-ts && cd frontend && npm install`
**Then** a working Vite React TypeScript app exists at `frontend/` with `src/`, `vite.config.ts`, `tsconfig.json`, `package.json`

**Given** the repository root
**When** the developer reviews the directory structure
**Then** `backend/app/main.py`, `backend/app/routers/`, `backend/app/models/`, `backend/app/schemas/`, `backend/app/database.py`, `backend/app/config.py`, `backend/tests/`, `backend/requirements.txt`, `backend/requirements-dev.txt`, `e2e/`, `docker-compose.yml`, `.env.example` all exist at the correct paths per architecture

**Given** the project root
**When** the developer reviews `.env.example`
**Then** all required environment variables are documented: `DATABASE_URL`, `CORS_ORIGINS` (backend) and `VITE_API_URL` (frontend build-time)

**Given** the project root
**When** the developer reviews `.gitignore`
**Then** `__pycache__/`, `*.pyc`, `.env`, `node_modules/`, `dist/`, `*.db` are excluded from version control

### Story 1.2: Backend Data Model & Migrations

> **Note on sequencing:** The `todos` table migration is established here in Epic 1 rather than in Epic 2 (where it is first used) as a deliberate architectural decision. Alembic requires an initialised migration history before any schema work can begin; creating migration `0001` in the foundation epic ensures the migration-first pattern is in place from day one and that Epic 2 stories can begin immediately without a schema setup prerequisite.

As a developer,
I want the Todo data model defined and managed by Alembic from day one,
So that schema history is tracked in version control and the database can be created or migrated repeatably.

**Acceptance Criteria:**

**Given** the backend directory
**When** `backend/app/config.py` is reviewed
**Then** it contains a `pydantic-settings` `Settings` class exposing `DATABASE_URL` and `CORS_ORIGINS` — no `os.environ.get()` calls anywhere in the codebase

**Given** the backend directory
**When** `backend/app/database.py` is reviewed
**Then** it contains an async SQLAlchemy engine created from `Settings.DATABASE_URL`, an `AsyncSession` factory, and a `get_db` async dependency — no raw SQL, no direct engine calls in route handlers

**Given** the backend directory
**When** `backend/app/models/todo.py` is reviewed
**Then** the `Todo` ORM model has exactly these columns: `id` (UUID, primary key), `text` (TEXT, NOT NULL), `completed` (BOOLEAN, default False), `created_at` (DATETIME, default now()), `user_id` (TEXT, NULLABLE) — and `Base.metadata.create_all()` is NOT called anywhere in production code

**Given** the backend directory
**When** `alembic upgrade head` is run against a fresh SQLite file
**Then** migration `0001_create_todos_table.py` runs without error and creates the `todos` table with all five columns

**Given** the backend directory
**When** `alembic downgrade -1` is run
**Then** the migration reverses cleanly and the `todos` table is dropped

### Story 1.3: Health Check Endpoint

As a developer,
I want a running FastAPI application with a health check endpoint,
So that Docker Compose and CI can verify the backend is alive before routing traffic to it.

**Acceptance Criteria:**

**Given** the backend is started with `uvicorn app.main:app`
**When** `GET /health` is requested
**Then** the response is `200 OK` with body `{"status": "ok"}`

**Given** the FastAPI app in `backend/app/main.py`
**When** the app is reviewed
**Then** `CORSMiddleware` is mounted with allowed origins read from `Settings.CORS_ORIGINS` — no hardcoded origins or wildcard `*`
**And** allowed methods are `GET, POST, PATCH, DELETE` only
**And** allowed headers are `Content-Type` only

**Given** the FastAPI app is running
**When** `GET /docs` is requested
**Then** the auto-generated Swagger UI loads successfully

**Given** a request arrives from an origin not in `CORS_ORIGINS`
**When** the CORS preflight is evaluated
**Then** the request is rejected — the wildcard `*` is never used

### Story 1.4: Docker Compose Dev Setup

As a developer,
I want the full stack runnable with a single `docker compose up` command,
So that onboarding is frictionless and the dev environment exactly mirrors production topology.

**Acceptance Criteria:**

**Given** the project root
**When** `docker compose up` is run
**Then** all three services start: `frontend` (Nginx, port 3000), `backend` (Uvicorn, port 8000), and the SQLite volume `todos_data` is mounted at `backend:/app/data`

**Given** the backend container starts
**When** the container entrypoint runs
**Then** `alembic upgrade head` executes before Uvicorn starts — the `todos` table exists before any request is served

**Given** the backend Dockerfile
**When** it is reviewed
**Then** it uses `python:3.12-slim`, runs as a non-root user, and does not contain hardcoded secret values

**Given** the frontend Dockerfile
**When** it is reviewed
**Then** it is a multi-stage build: stage 1 runs `npm run build`, stage 2 serves the `dist/` output via Nginx on port 3000
**And** `nginx.conf` routes all paths to `index.html` (SPA routing)

**Given** Docker Compose health checks are configured
**When** `docker compose ps` is run after startup
**Then** both `frontend` and `backend` services report `healthy` status

**Given** `docker-compose.override.yml` exists
**When** the developer runs `docker compose up` in dev mode
**Then** source directories are bind-mounted for hot-reload without rebuilding images

### Story 1.5: Tailwind Design Token System

As a developer,
I want all visual values defined as design tokens in `tailwind.config.ts` before any component work begins,
So that the entire UI is driven by a single source of truth with no hardcoded colours or spacing values.

**Acceptance Criteria:**

**Given** `frontend/tailwind.config.ts`
**When** it is reviewed
**Then** it defines the full colour palette as custom tokens: `color-bg` (`#F5F0E8`), `color-surface` (`#EDE8DF`), `color-border` (`#D4CEC4`), `color-text-primary` (`#2C2A25`), `color-text-secondary` (`#7A7469`), `color-text-muted` (`#B0A99F`), `color-accent` (`#5A7A5A`), `color-danger` (`#8B4A3A`), `color-ephemeral` (`#7A9A7A`)

**Given** `frontend/tailwind.config.ts`
**When** it is reviewed
**Then** it defines the spacing scale based on a 4px unit (4, 8, 12, 16, 24, 32, 48, 64px), max-content-width of `640px`, and Lora as the primary typeface via Google Fonts
**And** a `font-display: swap` strategy is applied and the font is either self-hosted or preloaded to protect LCP ≤1500ms (NFR-002)

**Given** any component file in `src/components/`
**When** it is reviewed
**Then** no hardcoded colour hex values or pixel spacing values appear — all visual values reference Tailwind token classes or CSS custom properties from the token system

**Given** the Tailwind config defines `color-accent` as `#5A7A5A` and `color-text-primary` as `#2C2A25`
**When** contrast is checked against `color-bg` (`#F5F0E8`)
**Then** all foreground/background pairings meet ≥ 4.5:1 WCAG AA contrast ratio

### Story 1.6: Playwright E2E Test Infrastructure

As a developer,
I want the Playwright test infrastructure configured at project setup,
So that E2E tests can be written alongside each epic rather than deferred to the end.

**Acceptance Criteria:**

**Given** `e2e/playwright.config.ts`
**When** it is reviewed
**Then** `baseURL` is configured from an environment variable (`PLAYWRIGHT_BASE_URL` or `VITE_API_URL`), and the browser matrix includes Chrome, Firefox, Safari, and Edge (latest 2 stable versions per PRD browser support matrix)

**Given** the project root
**When** `npx playwright install` is run
**Then** all four browser binaries are installed and the config is valid — `npx playwright test` runs (with zero spec files) without error

**Given** `package.json` at the project root (or `e2e/package.json`)
**When** it is reviewed
**Then** Playwright is listed as a dev dependency with a `test:e2e` script that runs `npx playwright test`

**Given** Docker Compose setup
**When** Playwright tests are run against the Dockerised stack
**Then** `baseURL` resolves to the running frontend container (port 3000) — no hardcoded localhost URLs in spec files

## Epic 2: Task Capture & Persistence

A user can open the app, add tasks, and find them waiting on return. The minimum working product — the core capture loop end-to-end.

### Story 2.1: Todo CRUD API (GET + POST)

As a user,
I want my tasks stored on the server and retrievable on every visit,
So that my todo list persists reliably across browser sessions.

**Acceptance Criteria:**

**Given** a running backend
**When** `POST /todos` is called with `{"text": "Buy oat milk"}` (min 1 char, max 4000 chars)
**Then** the response is `201 Created` with body `{"id": "<uuid>", "text": "Buy oat milk", "completed": false, "createdAt": "<iso8601>"}`
**And** all JSON fields are camelCase (Pydantic `alias_generator=to_camel`)

**Given** one or more todos exist in the database
**When** `GET /todos` is called
**Then** the response is `200 OK` with an array of todo objects ordered by `created_at` descending (newest first)

**Given** `POST /todos` is called with an empty string or text exceeding 4000 characters
**When** Pydantic validation runs
**Then** the response is `422 Unprocessable Entity` with a `{"detail": ...}` body — no 2xx response is returned for invalid input

**Given** the backend test suite (`tests/conftest.py`, `tests/test_todos.py`)
**When** `pytest` is run
**Then** all GET and POST endpoint tests pass against an in-memory SQLite test database — no production database is touched

### Story 2.2: Frontend API Service & TanStack Query Setup

As a developer,
I want a typed API service layer and TanStack Query configured,
So that all frontend data fetching is consistent, cached, and testable from the start.

**Acceptance Criteria:**

**Given** `src/types/todo.ts`
**When** it is reviewed
**Then** it exports a `Todo` TypeScript interface with fields `id: string`, `text: string`, `completed: boolean`, `createdAt: string` — matching the API camelCase contract exactly

**Given** `src/services/api.ts`
**When** it is reviewed
**Then** it exports typed functions for API calls; the base URL is read exclusively from `import.meta.env.VITE_API_URL` — no hardcoded URLs anywhere in the codebase

**Given** `src/queryClient.ts`
**When** it is reviewed
**Then** `QueryClient` is configured with `defaultOptions.queries.refetchOnWindowFocus: false`

**Given** `src/main.tsx`
**When** the app renders
**Then** `QueryClientProvider` wraps the component tree with the configured `QueryClient`

**Given** `src/hooks/useTodos.ts`
**When** it is reviewed
**Then** it uses `useQuery` with query key `["todos"]` and calls `api.getTodos()` — no alternative query keys are used

### Story 2.3: TodoInput Component & Create Flow

As a user,
I want an always-ready input field where I can type a task and press Enter to add it instantly,
So that capturing a thought requires zero extra clicks or navigation.

**Acceptance Criteria:**

**Given** the app loads on desktop
**When** the page finishes rendering
**Then** the `TodoInput` textarea is auto-focused — the cursor is blinking and ready without any click

**Given** the user types a task and presses Enter
**When** `useCreateTodo` mutation fires
**Then** the task appears in the list immediately (optimistic update via `onMutate`) before the API responds
**And** the input field clears and refocuses ready for the next entry

**Given** the user types a multi-line task
**When** the user presses Shift+Enter
**Then** a line break is inserted within the task text — the form is NOT submitted

**Given** the API call fails after an optimistic create
**When** `onError` fires in `useCreateTodo`
**Then** the optimistically added task is rolled back from the `["todos"]` cache
**And** `onSettled` invalidates `["todos"]` to confirm server state in all cases

**Given** the user presses Enter with an empty input field
**When** the submit handler runs
**Then** no API call is made and the input remains focused

**Given** `TodoInput.test.tsx`
**When** tests run
**Then** auto-focus, Enter submission, Shift+Enter line-break, and empty-submit no-op are all covered

### Story 2.4: TodoList & TodoItem (Basic) Components

As a user,
I want to see my full task list on every visit with tasks ordered newest first,
So that I always have an accurate view of what I've captured.

**Acceptance Criteria:**

**Given** the app loads and `useTodos` returns data
**When** `TodoList` renders
**Then** each todo is displayed as a `TodoItem` card (surface background `var(--surface)`, `border-radius: 8px`, `padding: 12px 14px`) showing the task text and creation timestamp
**And** the list is ordered newest first matching `GET /todos` response order

**Given** the `TodoList` component
**When** it is reviewed
**Then** it has `role="list"` and `aria-label="Your tasks"` on the list container

**Given** the app is running with tasks in the database
**When** the user closes and reopens the browser tab
**Then** all previously created tasks are present with their correct text — cross-session persistence (FR-010) is validated end-to-end

**Given** `TodoList.test.tsx` and `TodoItem.test.tsx`
**When** tests run
**Then** list rendering with multiple items and correct ordering are covered

**Given** `TodoApp.tsx`
**When** reviewed
**Then** it composes `TodoInput` above `TodoList` — the persistent input is always above the task list at all viewports

## Epic 3: Full Task Lifecycle

A user can mark tasks complete and delete them — with the full ancient-nature micro-interaction experience. Extends the working product with the complete lifecycle and its UX polish.

### Story 3.1: Todo PATCH & DELETE API

As a user,
I want to update and remove my tasks through the API,
So that my todo list accurately reflects my current intentions at all times.

**Acceptance Criteria:**

**Given** a todo exists with a known `id`
**When** `PATCH /todos/{id}` is called with `{"completed": true}`
**Then** the response is `200 OK` with the full updated todo object in camelCase JSON
**And** the `completed` field is `true` in the response and in the database

**Given** a todo exists with a known `id`
**When** `DELETE /todos/{id}` is called
**Then** the response is `204 No Content` with an empty body — never `{"message": "deleted"}` or any other body

**Given** a `PATCH` or `DELETE` request is made with an `id` that does not exist
**When** the route handler runs
**Then** the response is `404 Not Found` with body `{"detail": "Todo not found"}`
**And** an `HTTPException` is raised — never a 2xx response with an error payload

**Given** the backend test suite
**When** `pytest` is run
**Then** PATCH toggle-complete, PATCH with invalid id, DELETE success, and DELETE with invalid id are all covered with assertions on status codes and response bodies

### Story 3.2: Complete Todo Interaction

As a user,
I want to mark a task complete with a single click or tap,
So that I can track what I've accomplished with a satisfying, immediate visual response.

**Acceptance Criteria:**

**Given** a `TodoItem` card with an active task
**When** the user clicks or taps the circular checkbox
**Then** the Radix UI `Checkbox` fills with moss green (`#5A7A5A`) within 150ms (ease-out CSS transition)
**And** the task text gains strikethrough styling and opacity reduces to 0.55 within 200ms (ease-out CSS transition) — meeting FR-003's ≤200ms requirement

**Given** the completion toggle fires `useUpdateTodo`
**When** `onMutate` runs
**Then** the `["todos"]` cache is updated optimistically before the API responds — the UI changes without waiting for the server

**Given** the PATCH API call fails after optimistic update
**When** `onError` fires
**Then** the `["todos"]` cache is rolled back to the previous state and the checkbox returns to unchecked
**And** `onSettled` always invalidates `["todos"]` regardless of success or failure

**Given** a completed task is displayed
**When** it is reviewed against accessibility requirements
**Then** completion state uses BOTH strikethrough AND opacity reduction — never colour alone (WCAG 1.4.1)
**And** the Radix Checkbox exposes `aria-checked="true"` and an `aria-label="Mark '{task text}' as complete"` attribute

**Given** `TodoItem.test.tsx`
**When** tests run
**Then** checkbox click triggers optimistic update, completed visual state (strikethrough + opacity), and rollback on error are all covered

### Story 3.3: Delete Todo Interaction & EphemeralCopy

As a user,
I want to delete a task and receive a quiet philosophical acknowledgement of its passing,
So that deletion feels intentional and final — consistent with the ancient-nature product worldview.

**Acceptance Criteria:**

**Given** a `TodoItem` card
**When** the user hovers over it (desktop) or focuses it (keyboard)
**Then** a "remove" text button appears (opacity transitions from 0 to 1 over 150ms ease) in terracotta (`#8B4A3A`) — it is NOT visible by default

**Given** the user clicks "remove"
**When** `useDeleteTodo` fires `onMutate`
**Then** the todo is removed from the `["todos"]` cache immediately (optimistic delete) and the card begins its dissolution animation (opacity fade-out, 250ms ease-in)

**Given** the card dissolves
**When** the animation completes
**Then** `EphemeralCopy` renders inline where the card was with the text *"Gone, as all things are."* in sage mist (`#7A9A7A`), italic, 0.72rem
**And** the copy transitions: opacity 0→1 over 0.2s, holds for 1.5s, then fades 1→0 over 0.8s before the element is removed from the DOM
**And** `aria-live="polite"` is present on the `EphemeralCopy` element

**Given** the DELETE API call fails after optimistic delete
**When** `onError` fires
**Then** the todo is restored to the `["todos"]` cache and the card reappears
**And** `onSettled` always invalidates `["todos"]` regardless of outcome

**Given** the "remove" button
**When** reviewed for accessibility
**Then** it has `aria-label="Delete '{task text}'"` and meets the 44×44px minimum touch target size (WCAG 2.5.5)

**Given** `TodoItem.test.tsx`
**When** tests run
**Then** hover-reveal of delete affordance, optimistic delete, EphemeralCopy render/fade lifecycle, and rollback on error are covered

## Epic 4: Resilient & Polished Experience

The app works beautifully across all devices, in all states, for all users. All remaining states, responsiveness, WCAG AA, and production containerisation.

### Story 4.1: Empty, Loading & Error States

As a user,
I want the app to communicate clearly in every state — empty, loading, and error — without alarming me,
So that I always feel oriented and reassured, never confused or anxious.

**Acceptance Criteria:**

**Given** the todo list is empty (zero items)
**When** `TodoList` renders
**Then** `EmptyState` is displayed with the copy *"The grove is quiet. Plant the first seed."* — centred below the input, no illustration, no button
**And** when the first `TodoItem` card appears, `EmptyState` fades out via CSS opacity transition (FR-006)

**Given** the initial `GET /todos` fetch is in progress (`isLoading: true`)
**When** the fetch takes longer than 300ms
**Then** `LoadingState` renders 2–3 skeleton cards at task-card dimensions with a left-to-right shimmer animation (`var(--surface)` → `var(--border)` → `var(--surface)`)
**And** no spinner, no loading text, and `aria-busy="true"` is set on the list container (FR-007)

**Given** the `GET /todos` fetch fails
**When** `TodoList` renders the error state
**Then** `ErrorState` displays the copy *"Something went quiet. Try refreshing."* in `color-text-secondary` — calm, not alarming
**And** the existing todo list is NOT cleared — previously loaded items remain visible (FR-008, NFR-004)

**Given** a mutation (create/complete/delete) fails
**When** the `onError` handler fires
**Then** `ErrorState` appears inline in the list area without disrupting the `TodoInput` field above it
**And** the `TodoInput` remains functional — the user can still add tasks

**Given** `TodoList.test.tsx`
**When** tests run
**Then** empty state render, skeleton shimmer threshold (>300ms), error state with list preservation, and `aria-busy` toggling are all covered

### Story 4.3: Responsive Layout & Visual Polish

As a user,
I want the app to look and feel exactly as designed at every screen size — from a 320px phone to a 1440px desktop,
So that the ancient-nature aesthetic and interaction quality are consistent regardless of device.

**Acceptance Criteria:**

**Given** the app is viewed at any viewport from 320px to 1440px wide
**When** the layout renders
**Then** it is a single column with the `TodoInput` above `TodoList`, content centred at max-width 640px, with no layout restructuring across breakpoints

**Given** the app is viewed on a mobile viewport (< 768px)
**When** the `TodoInput` is rendered
**Then** horizontal padding is `16px`, a visible "Add" button (min 44px height, full width) appears below the input as a touch affordance, the keyboard does NOT auto-open on page load, and the placeholder reads *"What needs doing?"*

**Given** the app is viewed on a desktop viewport (≥ 1024px)
**When** the app loads
**Then** horizontal padding is `24px`, the `TodoInput` is auto-focused, hover states are active on `TodoItem` cards (border `var(--border)` appears, "remove" affordance reveals), and the placeholder reads *"What needs doing? Press Enter to add…"*

**Given** a `TodoItem` card
**When** it is rendered with the design token system applied
**Then** it displays: `background: var(--surface)`, `border-radius: 8px`, `padding: 12px 14px`, `border: 1px solid transparent` transitioning to `1px solid var(--border)` on hover (100ms ease)

**Given** the `TodoInput`
**When** it is rendered
**Then** it has a subtle inset shadow (`box-shadow: inset 0 1px 3px rgba(0,0,0,0.04)`), and on focus a moss ring (`0 0 0 3px rgba(90,122,90,0.15)`)

**Given** the app header area
**When** reviewed
**Then** it displays a small-caps "TO TEND" label (`text-xs`, `color-text-secondary`, `letter-spacing` uppercase) and uses Lora typeface for body text

**Given** the app is tested at 320px, 375px, 768px, 1024px, and 1440px viewports
**When** all three user journeys are completed at each size
**Then** all CRUD operations are accessible and functional — no overflow, no obscured controls, no broken layout (FR-009)

### Story 4.4: WCAG 2.1 AA Accessibility Audit

As a user who relies on keyboard navigation or assistive technology,
I want the app to be fully operable without a mouse and compatible with screen readers,
So that I can use the Todo App regardless of how I interact with my device.

**Acceptance Criteria:**

**Given** all three user journeys (create, manage, persistence)
**When** completed using keyboard only (Tab / Shift+Tab / Space / Enter — no mouse)
**Then** every action is reachable and operable: focus moves logically through input → task list, Space toggles the checkbox, Enter in the input submits, Enter/Space on the delete button deletes

**Given** all interactive elements (checkbox, delete button, input, Add button)
**When** focused via keyboard
**Then** a `2px solid var(--moss)` focus ring with `2px offset` is visible on all of them — no interactive element has an invisible focus state

**Given** the task list
**When** a new task is added
**Then** an `aria-live="polite"` region announces the new item to screen readers

**Given** an automated axe-core or Lighthouse accessibility audit is run against the running app
**When** the audit completes
**Then** zero critical or serious WCAG 2.1 AA violations are reported
**And** audit results are documented (pass/fail per relevant WCAG criterion)

**Given** all interactive elements on mobile
**When** their tap target sizes are measured
**Then** every interactive element meets the 44×44px minimum (WCAG 2.5.5)

**Given** semantic HTML is reviewed across all components
**When** the DOM is inspected
**Then** `<main>`, `<ul>` with `role="list"`, `<li>` items, and `<label>` associations are present — no div soup for structural elements

### Story 4.5: Playwright E2E Test Suite

As a developer,
I want automated end-to-end tests covering all three user journeys across the full browser matrix,
So that regressions in critical user flows are caught before release.

**Acceptance Criteria:**

**Given** `e2e/todo-create.spec.ts`
**When** the test runs
**Then** it covers Journey 1: app opens with auto-focused input → user types a task → presses Enter → task card appears instantly → input clears and refocuses → empty state is no longer visible

**Given** `e2e/todo-manage.spec.ts`
**When** the test runs
**Then** it covers Journey 2: task is marked complete (checkbox fills, strikethrough + opacity applied within 200ms) → task is deleted (card dissolves, ephemeral copy "Gone, as all things are." appears and fades)

**Given** `e2e/todo-persistence.spec.ts`
**When** the test runs
**Then** it covers Journey 3: tasks created → browser tab closed → tab reopened → all tasks present with correct completion states

**Given** `e2e/playwright.config.ts`
**When** reviewed
**Then** `baseURL` is configured from an environment variable, and the browser matrix includes Chrome, Firefox, Safari, and Edge (latest 2 stable versions per PRD browser support matrix)

**Given** all three spec files
**When** `npx playwright test` is run against the Dockerised stack
**Then** all tests pass with no flakiness across the full browser matrix

## Epic 5: Quality Assurance Activities

Ensure the Todo App meets quality, performance, accessibility, and security standards through targeted AI-assisted and tool-driven QA activities.

### Story 5.1: Test Coverage Analysis

As a developer,
I want comprehensive test coverage analysis across frontend, backend, and E2E layers,
So that untested paths are identified and meaningful coverage of at least 70% is achieved.

**Acceptance Criteria:**

**Given** the codebase has unit, integration, and E2E tests in place
**When** coverage analysis is run using AI-assisted review and coverage tooling (Vitest coverage for frontend, pytest-cov for backend)
**Then** a coverage report is produced identifying tested and untested paths
**And** any gaps below meaningful coverage thresholds are documented with remediation stories or tasks
**And** total meaningful coverage is at or above 70% across both frontend and backend

### Story 5.2: Performance Testing

As a developer,
I want application performance analysed using Chrome DevTools,
So that any performance regressions or issues are documented and resolved before V1 release.

**Acceptance Criteria:**

**Given** the application is running in a production-equivalent environment
**When** Chrome DevTools performance profiling is run against the three core user journeys (create, manage, persistence)
**Then** LCP, FCP, and TTI metrics are recorded and compared against NFR-002 (LCP ≤1500ms)
**And** any rendering bottlenecks, large bundle chunks, or slow API calls are documented
**And** all identified issues are either resolved or have a documented remediation plan

**Given** the backend API is running in a production-equivalent environment
**When** CRUD operations (GET /todos, POST /todos, PATCH /todos/{id}, DELETE /todos/{id}) are profiled under normal load (single user, standard broadband)
**Then** p95 response time for all endpoints is ≤300ms (NFR-001), documented in the performance report
**And** any endpoint exceeding the threshold is flagged with a remediation plan

### Story 5.3: Accessibility Testing

As a developer,
I want automated and manual accessibility audits to be run against the application,
So that WCAG 2.1 Level AA compliance (NFR-006) is verified before V1 release.

**Acceptance Criteria:**

**Given** the frontend application is running
**When** an accessibility audit is run via Lighthouse or axe-core (automated via Playwright)
**Then** zero critical or serious WCAG AA violations are reported
**And** all colour token pairings are verified at ≥ 4.5:1 contrast ratio
**And** all three user journeys are completable using keyboard navigation only
**And** audit results are documented with pass/fail status per WCAG criterion

### Story 5.4: Security Review

As a developer,
I want an AI-assisted security review of the codebase,
So that common vulnerabilities (XSS, injection, misconfiguration) are identified and remediated before V1 release.

**Acceptance Criteria:**

**Given** the complete frontend and backend codebase
**When** an AI-assisted security review is conducted against OWASP Top 10 categories relevant to this stack
**Then** all input validation paths are reviewed (Pydantic schemas, text field limits, UUID validation)
**And** CORS configuration is verified as restrictive (no wildcard `*`, explicit origin allowlist)
**And** any SQL injection vectors via SQLAlchemy ORM usage are reviewed
**And** frontend XSS exposure via user-supplied task text rendering is reviewed
**And** all findings are documented with severity and remediation status (resolved or accepted risk)

