# Issue Board

A self-hostable, open-source issue-tracking and board tool. Create boards, file issues, organize them with workflows, tags, and hierarchy, and collaborate with your team — or accept login-free submissions from guests.

Requirements and architecture are developed spec-first under [`openspec/`](openspec/); the specs are the source of truth for domain behavior.

## Features

- **Boards & issues** — per-board issues with human-readable ticket keys (e.g. `PROJ-12`), title, Markdown description, type, status, priority, assignee, and estimates.
- **List-first workspace** — full-text search, quick filters (status, type, priority, tag, assigned-to-me), sorting, and pagination, plus a cross-board dashboard.
- **Configurable workflows** — per-board issue types, statuses, and legal status transitions driven by a workflow matrix.
- **Tags, hierarchy & linking** — free-form ordered tags, unlimited-depth parent/child issues (cross-board allowed, cycle-guarded), and inline `#PROJ-12` references that render as links.
- **Collaboration** — comments and attachments, an activity tracker, notifications with per-user preferences and issue watching.
- **Auth & roles** — OAuth/OIDC, magic-link, and passkey (WebAuthn) login; per-board roles plus an instance super-admin; claimable *shadow users* so guests can submit issues without an account.
- **Audit** — an action/audit log over key operations.

> Features are delivered incrementally as OpenSpec changes — see [`openspec/changes/`](openspec/changes/) for what's proposed and in progress.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite, TanStack Router + Query, TypeScript, Tailwind CSS v4 — see [`frontend/`](frontend/) |
| Backend | Go, Gin, gqlgen (GraphQL), pgx/v5, hybrid GraphQL + REST — see [`backend/`](backend/) |
| Datastore | PostgreSQL |
| Auth | OAuth 2.0 / OIDC · Magic link · Passkeys (WebAuthn) |

## Repository layout

```
frontend/   React 19 SPA (Vite)    → see frontend/AGENTS.md
backend/    Go API service (Gin)   → see backend/AGENTS.md
openspec/   Specs, proposals, tasks (spec-driven workflow)
docs/       Background & requirements analysis
```

Contributor and agent guidance lives in [`AGENTS.md`](AGENTS.md) (and the per-folder `AGENTS.md` files).

## Development

Run the two sides in separate terminals.

**Backend** (from `backend/`):

```bash
go run ./cmd/server
```

API on http://localhost:8080. Requires a running PostgreSQL instance (connection string via `DATABASE_URL` env var).

**Frontend** (from `frontend/`):

```bash
pnpm install   # first time only
pnpm dev
```

App on http://localhost:3000, talking to the backend via `VITE_API_URL`.

**Prerequisites:** Go 1.23+, Node.js 20+, pnpm, and a PostgreSQL instance.

## Production

Build each side and run them behind your infrastructure of choice.

**Backend:**

```bash
cd backend
go build -o bin/server ./cmd/server
./bin/server
```

Single statically-linked binary. Container image via the provided `Dockerfile`.

**Frontend:**

```bash
cd frontend
pnpm install --frozen-lockfile
pnpm build
# serve dist/ with any static file server or CDN
```

**Configuration:** everything is externalized — never hardcode secrets, URLs, or ports.

- Backend: environment variables for database (`DATABASE_URL`), OIDC provider, magic-link email transport, VAPID keys, session secret, and super-admin designation.
- Frontend: `VITE_API_URL` pointing at the backend.
- Provide a reachable PostgreSQL instance and at least one configured auth method (OAuth/OIDC provider, or SMTP for magic link) — login requires it.

## License

Open source. See the license file for details.
