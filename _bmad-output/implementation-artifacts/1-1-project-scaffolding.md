# Story 1.1: Project Scaffolding

Status: review

## Story

As a developer,
I want the complete project directory structure initialised with the correct scaffolding tools,
so that all future stories have a consistent, agreed-upon foundation to build into.

## Acceptance Criteria

1. **Given** the repository is freshly cloned, **when** the developer runs `npm create vite@latest frontend -- --template react-ts && cd frontend && npm install`, **then** a working Vite React TypeScript app exists at `frontend/` with `src/`, `vite.config.ts`, `tsconfig.json`, `package.json`.

2. **Given** the repository root, **when** the developer reviews the directory structure, **then** `backend/app/main.py`, `backend/app/routers/`, `backend/app/models/`, `backend/app/schemas/`, `backend/app/database.py`, `backend/app/config.py`, `backend/tests/`, `backend/requirements.txt`, `backend/requirements-dev.txt`, `e2e/`, `docker-compose.yml`, `.env.example` all exist at the correct paths.

3. **Given** the project root, **when** the developer reviews `.env.example`, **then** all required environment variables are documented: `DATABASE_URL`, `CORS_ORIGINS` (backend) and `VITE_API_URL` (frontend build-time).

4. **Given** the project root, **when** the developer reviews `.gitignore`, **then** `__pycache__/`, `*.pyc`, `.env`, `node_modules/`, `dist/`, `*.db` are excluded from version control.

## Tasks / Subtasks

- [x] Task 1: Initialize frontend via Vite scaffold (AC: 1)
  - [x] Run `npm create vite@latest frontend -- --template react-ts` from project root
  - [x] Run `cd frontend && npm install`
  - [x] Verify scaffold produced: `src/`, `vite.config.ts`, `tsconfig.json`, `package.json`, `index.html`
  - [x] Do NOT modify any scaffold-generated files in this story

- [x] Task 2: Create backend directory structure manually (AC: 2)
  - [x] Create `backend/app/__init__.py` (empty)
  - [x] Create `backend/app/main.py` (minimal stub — see Dev Notes)
  - [x] Create `backend/app/config.py` (empty stub)
  - [x] Create `backend/app/database.py` (empty stub)
  - [x] Create `backend/app/routers/__init__.py` (empty)
  - [x] Create `backend/app/models/__init__.py` (empty)
  - [x] Create `backend/app/schemas/__init__.py` (empty)
  - [x] Create `backend/tests/__init__.py` (empty)
  - [x] Create `backend/tests/conftest.py` (empty pytest stub)
  - [x] Create `backend/requirements.txt` (see Dev Notes for exact content)
  - [x] Create `backend/requirements-dev.txt` (see Dev Notes for exact content)

- [x] Task 3: Create root-level project files (AC: 2, 3, 4)
  - [x] Create `docker-compose.yml` (service stubs — see Dev Notes)
  - [x] Create `docker-compose.override.yml` (dev bind mount stubs — see Dev Notes)
  - [x] Create `.env.example` (EXACT content specified in Dev Notes)
  - [x] Create `.gitignore` (EXACT content specified in Dev Notes)
  - [x] Create `e2e/.gitkeep` to preserve E2E directory in git

- [x] Task 4: Verify structure completeness (AC: 1–4)
  - [x] Run file-existence checks per the verification commands in Dev Notes
  - [x] Confirm no alembic/, alembic.ini created (deferred to Story 1.2)
  - [x] Confirm no Tailwind/Radix installed (deferred to Story 1.5)
  - [x] Confirm no Playwright config created (deferred to Story 1.6)

## Dev Notes

### Scope Boundaries — What This Story Does and Does NOT Do

This is the pure scaffolding story. **No working features. No running code.** Every future story builds INTO this skeleton.

| In Scope (Story 1.1) | Deferred Story |
|---|---|
| Vite `react-ts` scaffold + `npm install` | — |
| Backend directory skeleton + stub files | — |
| `requirements.txt` / `requirements-dev.txt` | — |
| `docker-compose.yml` service stubs | Story 1.4 (fully wired) |
| `.env.example`, `.gitignore` | — |
| `e2e/` directory created | Story 1.6 (Playwright config) |
| **`alembic init` + `alembic.ini`** | **Story 1.2** |
| **Tailwind CSS + Radix UI install** | **Story 1.5** |
| **FastAPI CORS + health endpoint** | **Story 1.3** |
| **`backend/app/config.py` Settings class** | **Story 1.2** |
| **`backend/app/database.py` engine setup** | **Story 1.2** |

---

### Frontend Scaffold — Exact Command

```bash
# Run from the project root (where docker-compose.yml lives)
npm create vite@latest frontend -- --template react-ts
cd frontend && npm install
```

**create-vite latest stable:** `9.0.6` (released 2026-04-23)

**Important: Vite 9 template differences from older docs:**
- The template may produce `tsconfig.app.json` instead of `tsconfig.node.json` — **accept whatever the template generates, do not rename**.
- ESLint config file may be `eslint.config.js` (flat config) rather than `.eslintrc.*` — do not change.
- Do NOT run `npm run dev` or test the frontend in this story; that is validated in later stories when code is added.

**Do NOT touch any scaffold-generated files** — no changes to `src/App.tsx`, `src/main.tsx`, `src/index.css`, etc. Those are modified in Stories 2.x.

---

### Backend Stub File Contents

All backend files are stubs in this story. They must exist with correct names and minimal valid Python. Full implementation in later stories.

**`backend/app/main.py`** — minimal import stub only:
```python
from fastapi import FastAPI

app = FastAPI()
```
> CORS middleware, routers, and lifespan hook are added in Story 1.3. Do NOT add them here.

**`backend/app/config.py`** — empty stub:
```python
# Implemented in Story 1.2
```

**`backend/app/database.py`** — empty stub:
```python
# Implemented in Story 1.2
```

**All `__init__.py` files** — empty (just the file, no content needed).

**`backend/tests/conftest.py`** — minimal pytest stub:
```python
# Test fixtures implemented in Story 1.2 and later
```

---

### `backend/requirements.txt` — Exact Content

```
fastapi[standard]==0.136.1
sqlalchemy[asyncio]>=2.0,<3.0
aiosqlite>=0.20,<1.0
alembic==1.18.4
pydantic-settings>=2.0,<3.0
```

> Package version rationale: FastAPI 0.136.1 is confirmed latest stable (2026-04-23). Alembic 1.18.4 is confirmed latest stable (2026-02-10). SQLAlchemy and aiosqlite use compatible-release pins to allow patch updates without breaking changes. `fastapi[standard]` includes uvicorn and httpx.

---

### `backend/requirements-dev.txt` — Exact Content

```
pytest>=8.0,<10.0
httpx>=0.28,<1.0
pytest-asyncio>=0.24,<1.0
```

> `httpx` is required as the ASGI test client for FastAPI async tests. `pytest-asyncio` handles async test coroutines.

---

### `.env.example` — EXACT Required Content

```
# Backend
DATABASE_URL=sqlite+aiosqlite:///./data/todos.db
CORS_ORIGINS=http://localhost:5173

# Frontend (build-time)
VITE_API_URL=http://localhost:8000
```

> This exact set of variables satisfies AC-3. `DATABASE_URL` uses the async SQLite driver (`aiosqlite`). The SQLite file path `./data/todos.db` aligns with the Docker Compose volume mount at `todos_data:/app/data`.

---

### `.gitignore` — Minimum Required Content (extend as needed)

```
# Python
__pycache__/
*.pyc
.env

# SQLite
*.db

# Node
node_modules/
dist/

# macOS
.DS_Store

# IDE
.vscode/
.idea/
```

> AC-4 requires `__pycache__/`, `*.pyc`, `.env`, `node_modules/`, `dist/`, `*.db` — all included above.

---

### `docker-compose.yml` — Service Stub (fully wired in Story 1.4)

```yaml
version: "3.9"

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - todos_data:/app/data

volumes:
  todos_data:
```

> Dockerfile for each service, health checks, `alembic upgrade head` entrypoint, and non-root user configuration are all added in Story 1.4. This stub only establishes service names and the volume that all later stories depend on.

---

### `docker-compose.override.yml` — Dev Bind Mount Stub

```yaml
version: "3.9"

services:
  frontend:
    volumes:
      - ./frontend/src:/app/src  # hot reload placeholder

  backend:
    volumes:
      - ./backend:/app  # hot reload placeholder
```

> Full hot-reload configuration (with proper uvicorn `--reload` and Vite dev server) is implemented in Story 1.4.

---

### Complete Expected File Tree After Story 1.1

```
todo-app/
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
├── docker-compose.override.yml
├── e2e/
│   └── .gitkeep
├── frontend/                   ← created by Vite scaffold
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── tsconfig.app.json       ← or tsconfig.node.json (Vite decides)
│   ├── vite.config.ts
│   ├── public/
│   └── src/
│       ├── App.css
│       ├── App.tsx
│       ├── assets/
│       ├── index.css
│       ├── main.tsx
│       └── vite-env.d.ts
└── backend/
    ├── requirements.txt
    ├── requirements-dev.txt
    └── app/
        ├── __init__.py
        ├── main.py
        ├── config.py
        ├── database.py
        ├── routers/
        │   └── __init__.py
        ├── models/
        │   └── __init__.py
        ├── schemas/
        │   └── __init__.py
        └── tests/
            ├── __init__.py
            └── conftest.py
```

> `alembic/`, `alembic.ini`, `backend/Dockerfile`, `frontend/Dockerfile`, `nginx.conf`, `tailwind.config.ts` are NOT created in this story.

---

### Naming Conventions (Architecture-Mandated)

| Element | Convention | Example |
|---|---|---|
| Frontend directory | `frontend/` | not `client/`, `web/`, or `app/` |
| Backend directory | `backend/` | not `server/`, `api/`, or `service/` |
| E2E directory | `e2e/` at project root | not `tests/e2e/` or `cypress/` |
| Python files | `snake_case.py` | `main.py`, `database.py` |
| Python packages | must have `__init__.py` | all `app/`, `routers/`, etc. |

---

### Testing Standards for This Story

No automated tests are required for Story 1.1. Verification is structural (file existence).

**Manual verification commands:**
```bash
# AC-1: Frontend scaffold
ls frontend/src frontend/vite.config.ts frontend/tsconfig.json frontend/package.json

# AC-2: Backend structure
ls backend/app/main.py \
   backend/app/routers/__init__.py \
   backend/app/models/__init__.py \
   backend/app/schemas/__init__.py \
   backend/app/database.py \
   backend/app/config.py \
   backend/tests/__init__.py \
   backend/requirements.txt \
   backend/requirements-dev.txt

# AC-2 cont: Root files
ls e2e/ docker-compose.yml .env.example

# AC-3: .env.example has all three required vars
grep -E "DATABASE_URL|CORS_ORIGINS|VITE_API_URL" .env.example | wc -l
# Expected output: 3

# AC-4: .gitignore excludes required entries
grep -c "__pycache__\|\.pyc\|\.env\|node_modules\|dist\|\.db" .gitignore
# Expected output: 6 (or more if combined on lines)
```

### Project Structure Notes

- The architecture document defines the project root as `todo-app/` but since the repo root IS the project, all paths resolve from the repo root.
- `frontend/src/` directory layout (components, hooks, services, types) is NOT created here — those subdirectories are created in Stories 2.x when actual source files are first needed.
- The Vite template will create `src/App.tsx`, `src/main.tsx` etc. as scaffold defaults. These will be replaced in later stories. Do not delete them in this story.

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Starter Templates — Vite React TypeScript]
- [Source: _bmad-output/planning-artifacts/architecture.md#Starter Templates — FastAPI + SQLite]
- [Source: _bmad-output/planning-artifacts/architecture.md#Complete Project Directory Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#Environment Variables table]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.1: Project Scaffolding]
- [Source: _bmad-output/planning-artifacts/epics.md#Additional Requirements — Starter Template]

## Dev Agent Record

### Agent Model Used

Claude Sonnet 4.6 (GitHub Copilot)

### Debug Log References

- Vite 9.0.6 scaffold auto-started dev server after `npm install`; exited cleanly with `q`.
- `tsconfig.app.json` was NOT produced — template generated `tsconfig.json` only (standard for this template version).

### Completion Notes List

- ✅ Task 1: Vite react-ts scaffold created via `npm create vite@latest frontend -- --template react-ts`. Dependencies installed (153 packages, 0 vulnerabilities). All AC-1 artifacts verified: `src/`, `vite.config.ts`, `tsconfig.json`, `package.json`, `index.html`.
- ✅ Task 2: Backend skeleton created manually. All 11 files created: `app/__init__.py`, `app/main.py` (FastAPI stub), `app/config.py` (stub), `app/database.py` (stub), `app/routers/__init__.py`, `app/models/__init__.py`, `app/schemas/__init__.py`, `tests/__init__.py`, `tests/conftest.py`, `requirements.txt` (pinned versions), `requirements-dev.txt`.
- ✅ Task 3: Root-level files created: `docker-compose.yml` (service stubs), `docker-compose.override.yml` (dev bind mount stubs), `.env.example` (3 required vars), `.gitignore` (all 6 required exclusions), `e2e/.gitkeep`.
- ✅ Task 4: All AC verification checks passed. No alembic, no Playwright config, no Tailwind installed — all deferred correctly.

### File List

- `frontend/` (directory — created by Vite scaffold, all contents)
- `backend/app/__init__.py`
- `backend/app/main.py`
- `backend/app/config.py`
- `backend/app/database.py`
- `backend/app/routers/__init__.py`
- `backend/app/models/__init__.py`
- `backend/app/schemas/__init__.py`
- `backend/tests/__init__.py`
- `backend/tests/conftest.py`
- `backend/requirements.txt`
- `backend/requirements-dev.txt`
- `docker-compose.yml`
- `docker-compose.override.yml`
- `.env.example`
- `.gitignore`
- `e2e/.gitkeep`
