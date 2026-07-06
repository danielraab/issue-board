# Issue Board

A self-hostable, open-source issue-tracking and board tool. Create boards, file issues, organize them with workflows, tags, and hierarchy, and collaborate with your team — or accept login-free submissions from guests.

Requirements and architecture are developed spec-first under [`openspec/`](openspec/); the specs are the source of truth for domain behavior.

## Features

- **Boards & issues** — per-board issues with human-readable ticket keys (e.g. `PROJ-12`), title, Markdown description, type, status, priority, assignee, and estimates.
- **List-first workspace** — full-text search, quick filters (status, type, priority, tag, assigned-to-me), sorting, and pagination, plus a cross-board dashboard.
- **Configurable workflows** — per-board issue types, statuses, and legal status transitions driven by a workflow matrix.
- **Tags, hierarchy & linking** — free-form ordered tags, unlimited-depth parent/child issues (cross-board allowed, cycle-guarded), and inline `#PROJ-12` references that render as links.
- **Collaboration** — comments and attachments, an activity tracker, notifications with per-user preferences and issue watching.
- **Auth & roles** — OAuth/OIDC login, per-board roles plus an instance super-admin, and claimable *shadow users* so guests can submit issues without an account.
- **Audit** — an action/audit log over key operations.

> Features are delivered incrementally as OpenSpec changes — see [`openspec/changes/`](openspec/changes/) for what's proposed and in progress.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4 — see [`frontend/`](frontend/) |
| Backend | Quarkus 3.37 (Java 25), Gradle, hybrid GraphQL + REST — see [`backend/`](backend/) |
| Datastore | PostgreSQL |
| Auth | OAuth 2.0 / OIDC |

## Repository layout

```
frontend/   Next.js web app        → see frontend/AGENTS.md
backend/    Quarkus API service    → see backend/AGENTS.md
openspec/   Specs, proposals, tasks (spec-driven workflow)
docs/       Background & requirements analysis
```

Contributor and agent guidance lives in [`AGENTS.md`](AGENTS.md) (and the per-folder `AGENTS.md` files).

## Development

Run the two sides in separate terminals.

**Backend** (from `backend/`):

```bash
./gradlew quarkusDev
```

Live-reloading API on http://localhost:8080 (Dev UI at `/q/dev/`). Quarkus Dev Services auto-provisions a PostgreSQL container in dev mode, so no local database setup is required.

**Frontend** (from `frontend/`):

```bash
pnpm install   # first time only
pnpm dev
```

App on http://localhost:3000, proxying to the backend.

**Prerequisites:** JDK 25, Node.js 20+, and pnpm. For native backend builds, GraalVM.

## Production

Build each side and run them behind your infrastructure of choice.

**Backend:**

```bash
cd backend
./gradlew build                                  # JVM runner → build/quarkus-app/
# or a native executable (GraalVM required):
./gradlew build -Dquarkus.native.enabled=true
```

Run the JVM build with `java -jar build/quarkus-app/quarkus-run.jar`, or use the provided container images in [`backend/src/main/docker/`](backend/src/main/docker/) (`Dockerfile.jvm`, `Dockerfile.native`, ...).

**Frontend:**

```bash
cd frontend
pnpm install --frozen-lockfile
pnpm build
pnpm start
```

**Configuration:** everything is externalized — never hardcode secrets, URLs, or ports.

- Backend: `application.properties` with `%prod` profile overrides, or environment variables (e.g. datasource, OIDC provider, super-admin designation).
- Frontend: environment variables (backend base URL; use `NEXT_PUBLIC_*` only for values safe in the browser).
- Provide a reachable PostgreSQL instance and at least one configured OAuth/OIDC provider — login requires it.

## License

Open source. See the license file for details.
