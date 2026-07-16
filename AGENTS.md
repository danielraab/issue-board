# AGENTS.md — Issue Board

Root guidance for AI agents and contributors. This file orients you; the per-area files hold the detailed conventions.

## What this is

**Issue Board** — a self-hostable, open-source issue-tracking / board tool. Requirements and architecture are captured spec-first in `openspec/` (roles: Requirements Engineer + Software/Systems Architect). Read the specs before building; they are the source of truth for domain behavior.

## Repository layout

| Path | What it is | Detailed guide |
| --- | --- | --- |
| `frontend/` | React 19 + Vite + TanStack Router/Query + TypeScript + Tailwind v4, pnpm, Biome | [`frontend/AGENTS.md`](frontend/AGENTS.md) |
| `backend/` | Go + Gin + gqlgen + pgx/v5, hybrid GraphQL + REST, PostgreSQL | [`backend/AGENTS.md`](backend/AGENTS.md) |
| `openspec/` | Spec-driven change proposals, specs, and tasks (OpenSpec) | see below |
| `docs/` | Background material (requirements analysis, design chats) | — |

**When working inside `frontend/` or `backend/`, follow that folder's `AGENTS.md`.** Those files define the stack, commands, and architecture conventions for each side.

## Architecture at a glance

- **Frontend ↔ Backend** communicate over a **hybrid GraphQL + REST** API. The frontend is a client-side SPA (React 19 + Vite); all data fetching happens in the browser via TanStack Query against the Go backend.
- **Backend** is a layered Go service (Gin handler / gqlgen resolver → service → store) backed by **PostgreSQL** via pgx/v5. Authentication supports **OAuth/OIDC**, **magic link**, and **passkeys (WebAuthn)**; sessions are stored server-side with an httpOnly cookie. Authorization is **per-board roles** plus an instance super-admin.
- **Domain core**: users (including claimable shadow users for login-free submissions), boards, and issues (tickets with per-board keys, statuses, workflows, tags, hierarchy). See `openspec/changes/` for the full model.

## Spec-driven workflow (OpenSpec)

Work is organized as **changes** under `openspec/changes/<change-name>/`, each with a `proposal.md`, `design.md`, `tasks.md`, and delta `specs/`. Merged capabilities live under `openspec/specs/`.

- Before implementing a feature, read the relevant change's `proposal.md` and `design.md`, and work through its `tasks.md`.
- Prefer the OpenSpec skills/commands (propose, apply, archive, sync) for creating and evolving changes rather than editing spec files ad hoc.
- Keep code aligned with the specs; if reality diverges, update the spec via a change rather than letting them drift.

## Working agreements

- Match existing code style in each area; let the area's tooling (Biome for frontend, Gradle/Java conventions for backend) own formatting.
- Run each side's lint/build/test before considering a change done (see the per-folder guides).
- Never commit build artifacts, `node_modules/`, `build/`, `.gradle/`, or lockfiles for the wrong package manager.
- Don't hardcode secrets, URLs, or ports — externalize via environment/config.
