# AGENTS.md — Backend (Go)

Guidance for AI agents and contributors working in `backend/`. Keep this file current when conventions change.

## Stack

- **Go 1.23+** — language and runtime
- **Gin** — HTTP router, middleware, and request binding
- **gqlgen** — GraphQL, schema-first code generation (`schema.graphql` is the source of truth)
- **pgx/v5** + **pgxpool** — PostgreSQL driver and connection pool (no ORM)
- **golang-migrate** — versioned SQL migration files, run at startup
- **golang.org/x/oauth2** + **coreos/go-oidc/v3** — OAuth 2.0 / OIDC login
- **go-webauthn/webauthn** — Passkey (WebAuthn/FIDO2) registration and authentication
- Custom magic-link implementation (token generation, email send, one-time verification)

## Project layout

```
backend/
├── cmd/server/         main.go — entry point, wires dependencies, starts Gin
├── internal/
│   ├── graph/          gqlgen-generated code + resolver implementations
│   ├── service/        business logic (one file per domain area)
│   ├── store/          PostgreSQL queries via pgx/v5 (one file per domain area)
│   ├── domain/         domain types, enums, and interfaces
│   ├── auth/           OAuth, magic-link, and passkey handlers + session management
│   └── middleware/     Gin middleware (session auth, CORS, request logging)
├── migrations/         SQL migration files (up/down, numbered)
├── schema.graphql      GraphQL schema — edit this, then run go generate
└── gqlgen.yml          gqlgen configuration
```

## Commands

Run from `backend/`:

- `go run ./cmd/server` — start the dev server at http://localhost:8080
- `go test ./...` — run all tests
- `go build -o bin/server ./cmd/server` — production build
- `go generate ./...` — regenerate gqlgen code after `schema.graphql` changes
- `go vet ./...` — static analysis; run before finishing a change

## Architecture conventions

- **Layered**: Gin handler / gqlgen resolver → service → store. Business logic never lives in handlers or resolvers; only wiring, binding, and response shaping go there.
- **gqlgen**: define the schema first in `schema.graphql`, run `go generate`, then implement the generated resolver interfaces in `internal/graph/`. Never hand-edit generated files.
- **pgx/v5**: use `pgxpool.Pool` everywhere (injected via constructor). Prefer `pgx.RowToStructByName[T]` for scanning. Write SQL directly — no query builder, no ORM.
- **Migrations**: versioned SQL files in `migrations/`; golang-migrate runs them at server start. Never mutate the database schema outside a migration.
- **Sessions**: server-side sessions stored in the `sessions` table. The session ID travels only in an `httpOnly; Secure; SameSite=Lax` cookie — never in a response body or URL. The auth middleware reads the cookie, loads the session, and attaches the resolved `*domain.User` to the Gin context.
- **Auth handlers** live in `internal/auth/`: one file each for OAuth (`oauth.go`), magic link (`magic_link.go`), and passkeys (`passkey.go`). They share the session-creation helper.
- **Dependency injection** is constructor-based (plain Go structs with injected fields). No DI framework.
- **Secrets** never hardcoded — all configuration via environment variables or a config struct populated at startup.
- **CORS, timeouts, and SSRF guards** are middleware/client-level concerns — enforce them there, not scattered through handlers.

## Backend integration

- **GraphQL** endpoint: `POST /graphql` — all structured domain queries and mutations.
- **REST** endpoints: auth flows (`/auth/*`), file uploads (`/upload`), and health (`/health`). Uploads are REST because GraphQL multipart is awkward for streaming.
- The frontend base URL and allowed CORS origins are set via environment variables.

## Conventions & gotchas

- `go generate` must be re-run whenever `schema.graphql` changes; otherwise the resolver interfaces drift.
- pgx v5 uses `pgx.CollectRows` / `pgx.CollectOneRow` — not `sql.Rows.Scan` patterns from the standard library.
- The `sessions` table uses a short TTL; the middleware must reject expired sessions without a panic.
- This project is **spec-driven** via OpenSpec (see root `AGENTS.md`). Check the relevant change under `openspec/changes/` before building a feature.
