## Context

This is the foundational change for a self-hostable, open-source issue board. Target stack (from requirements analysis): Quarkus (Java) backend, PostgreSQL, Next.js frontend, hybrid GraphQL + REST API. This change introduces identity and authorization; no prior specs exist. Everything downstream (issues, comments, notifications, actions) references `users` and `boards`.

## Goals / Non-Goals

**Goals:**
- OAuth-only authentication with pluggable providers.
- Persistent shadow users that preserve relational integrity for login-free submissions and can be claimed in place.
- Per-board role model with three roles.
- GDPR-compliant anonymization that never breaks foreign keys.
- A ticket-key sequencing primitive per board.

**Non-Goals:**
- The actual issue-creation flow that consumes shadow users and the ticket sequence (see `issues-core`).
- Guest anti-spam measures (captcha/rate-limiting) — noted as a risk, deferred.
- Real-time updates.

## Decisions

**Single `users` table for both shadow and registered accounts.**
`user_kind ∈ {SHADOW, REGISTERED}` discriminates the two; `is_active` is a separate flag used solely for anonymization/deletion. Rationale: claiming a shadow account must preserve the same UUID so all FKs (issues.creator_id, comments.author_id) transfer for free. A single table with an in-place upgrade achieves this with zero data migration. Alternative considered: separate `guests` table merged on claim — rejected because it forces rewriting every referencing row at claim time.

**Email is the identity bridge for claiming.** Claim-by-email keys on the verified OAuth email matching an existing shadow account's email. Rationale: it's the only stable link between a guest submission and a later login. Trade-off: trusts the OAuth provider's email verification; unverified-email providers must be excluded from the claim path.

**Roles are per-board, plus one instance-level super-admin.** `board_members(board_id, user_id, role)` with a composite PK handles board-scoped roles (the same person is admin on one board, member on another). Separately, an **instance super-administrator** exists for bootstrap: creating boards and managing the global type/status catalogs — actions that have no board to be scoped to. Super-admin is designated by operator configuration (e.g. a configured email, or the first user to sign in on a fresh instance). Rationale: a purely board-scoped model has a chicken-and-egg problem (no one can create the first board or curate global catalogs). Alternative (seed a board+admin via CLI/config only) rejected as clumsier than a first-class instance role.

**Ticket-key sequencing via a per-board counter.** Each board owns a `current_ticket_sequence`. Key generation increments it atomically. Options: (a) a dedicated PostgreSQL sequence per board, (b) a counter column updated under row lock / `UPDATE ... RETURNING`. Decision: counter column with atomic `UPDATE ... RETURNING` — avoids dynamic DDL (creating a sequence per board) while guaranteeing uniqueness and no reuse under concurrency. Gaps are acceptable; uniqueness and monotonicity are the contract, not gaplessness.

**Anonymization = update, never delete.** Deleting a user row would orphan issues/comments or force cascade deletes that destroy team history. Anonymization sets display name to a placeholder, clears/irreversibly hashes email, and sets `is_active = false`. Same routine covers shadow and registered users.

## Risks / Trade-offs

- **Guest spam** (public creation creates shadow users freely) → out of scope here; must be addressed with rate-limiting/captcha before enabling public boards in production. Flagged for `issues-core`/deployment.
- **Email collision / spoofed guest email** → a guest can type any email; when the real owner later logs in they inherit those submissions. Accepted as authorship attribution only (no private data exposure), but must be a documented, deliberate assumption.
- **OAuth provider without verified email** → claiming could attach to a wrong account. Mitigation: only run the claim path for providers that assert email verification.
- **Atomic counter contention** on very high create throughput → single-row update per board serializes creation within a board; acceptable at expected scale.

## Migration Plan

Greenfield: create `users`, `boards`, `board_members` tables and OAuth configuration. No rollback of prior data needed. Deployment gate: at least one OAuth provider must be configured for login to function.

## Resolved Questions

- **OAuth providers**: Generic OIDC only for the MVP — no provider-specific presets. Any standards-compliant provider is configured generically.
- **Instance super-admin**: Yes — a first-class instance-level super-administrator (designated by operator configuration) creates boards and manages global catalogs, distinct from per-board ADMIN.
