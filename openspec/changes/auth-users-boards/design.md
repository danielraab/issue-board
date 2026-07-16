## Context

This is the foundational change for a self-hostable, open-source issue board. Target stack: Go + Gin backend, PostgreSQL, React 19 + Vite frontend, hybrid GraphQL + REST API. This change introduces identity and authorization; no prior specs exist. Everything downstream (issues, comments, notifications, actions) references `users` and `boards`.

## Goals / Non-Goals

**Goals:**
- Multi-method authentication: OAuth/OIDC, email magic link, and passkeys (WebAuthn/FIDO2). All three methods are anchored to the same email address; one account can have credentials for all three.
- Persistent shadow users that preserve relational integrity for login-free submissions and can be claimed in place.
- Per-board role model with three roles.
- GDPR-compliant anonymization that never breaks foreign keys.
- A ticket-key sequencing primitive per board.
- Server-side sessions stored in PostgreSQL; session ID in an httpOnly secure cookie only.

**Non-Goals:**
- The actual issue-creation flow that consumes shadow users and the ticket sequence (see `issues-core`).
- Guest anti-spam measures (captcha/rate-limiting) — noted as a risk, deferred.
- Real-time updates.

## Decisions

**Single `users` table for both shadow and registered accounts.**
`user_kind ∈ {SHADOW, REGISTERED}` discriminates the two; `is_active` is a separate flag used solely for anonymization/deletion. Rationale: claiming a shadow account must preserve the same UUID so all FKs (issues.creator_id, comments.author_id) transfer for free. A single table with an in-place upgrade achieves this with zero data migration. Alternative considered: separate `guests` table merged on claim — rejected because it forces rewriting every referencing row at claim time.

**`user_credentials` table separates identity from auth methods.**
Rather than storing OAuth fields on the `users` row, a separate `user_credentials` table links credentials to a user: `(id, user_id, method ∈ {OAUTH, PASSKEY})`. OAuth rows carry `(provider, subject)`; passkey rows carry `(credential_id bytea, public_key bytea, sign_count bigint)`. Rationale: one user can have credentials for all three auth methods without nullable columns proliferating on `users`. Magic link has no persistent credential — tokens are one-time and live in `magic_link_tokens`.

**Magic link via one-time tokens in `magic_link_tokens`.**
Columns: `(token text PK [hashed], user_id FK, expires_at, used_at nullable)`. Flow: user submits email → server upserts user (or finds existing) → mints token → sends email → user clicks link → server verifies token (not expired, not used) → marks used → creates session. The email is a first-class auth step, not just a recovery mechanism. Rationale: simpler than OAuth for self-hosters who don't want to configure a provider, and aligns naturally with the shadow-user claim flow (email is already the identity bridge).

**Passkeys via WebAuthn (`go-webauthn/webauthn`).**
Registration is post-login only: a user must first be logged in (via OAuth or magic link) before registering a passkey credential. After a user's first magic-link session, the frontend displays a one-time hint prompting passkey setup; the hint disappears once a passkey is registered or the user explicitly dismisses it (tracked by `passkey_hint_dismissed_at` on the user row). Authentication flow: browser calls `navigator.credentials.get()` with a server-issued challenge → server verifies the signed assertion against the stored public key. Rationale: passkeys improve UX without adding operational burden (no SMTP required), and a post-login registration gate avoids bootstrapping problems.

**Email is the identity bridge for claiming.**
Claim-by-email keys on the verified email from whichever auth method resolves the identity, matching an existing shadow account's email. Rationale: it's the only stable link between a guest submission and a later login. Trade-off: trusts the auth provider's email verification; for OAuth, only run the claim path for providers that assert email verification.

**Server-side sessions in PostgreSQL.**
`sessions(id UUID PK, user_id FK, expires_at, created_at)`. The session ID is set as an `httpOnly; Secure; SameSite=Lax` cookie — never returned in a response body. The Go auth middleware reads the cookie, loads the session row, and attaches the resolved user to the Gin context. Rationale: server-side sessions can be invalidated immediately (logout, account deletion) and require no JWT key management. PostgreSQL is already in the stack, so no additional service is needed.

**Roles are per-board, plus one instance-level super-admin.**
`board_members(board_id, user_id, role)` with a composite PK handles board-scoped roles (the same person is admin on one board, member on another). Separately, an **instance super-administrator** exists for bootstrap: creating boards and managing the global type/status catalogs — actions that have no board to be scoped to. Super-admin is designated by operator configuration (e.g. a configured email, or the first user to sign in on a fresh instance). Rationale: a purely board-scoped model has a chicken-and-egg problem (no one can create the first board or curate global catalogs). Alternative (seed a board+admin via CLI/config only) rejected as clumsier than a first-class instance role.

**Ticket-key sequencing via a per-board counter.**
Each board owns a `current_ticket_sequence`. Key generation increments it atomically with `UPDATE boards SET current_ticket_sequence = current_ticket_sequence + 1 WHERE id = $1 RETURNING current_ticket_sequence`. Options: (a) a dedicated PostgreSQL sequence per board, (b) a counter column updated under row lock. Decision: counter column — avoids dynamic DDL while guaranteeing uniqueness and no reuse under concurrency. Gaps are acceptable; uniqueness and monotonicity are the contract, not gaplessness.

**Anonymization = update, never delete.**
Deleting a user row would orphan issues/comments or force cascade deletes that destroy team history. Anonymization sets display name to a placeholder, clears/irreversibly hashes email, and sets `is_active = false`. Same routine covers shadow and registered users.

## Risks / Trade-offs

- **Guest spam** (public creation creates shadow users freely) → out of scope here; must be addressed with rate-limiting/captcha before enabling public boards in production. Flagged for `issues-core`/deployment.
- **Email collision / spoofed guest email** → a guest can type any email; when the real owner later logs in they inherit those submissions. Accepted as authorship attribution only (no private data exposure), but must be a documented, deliberate assumption.
- **OAuth provider without verified email** → claiming could attach to a wrong account. Mitigation: only run the claim path for providers that assert email verification.
- **Atomic counter contention** on very high create throughput → single-row update per board serializes creation within a board; acceptable at expected scale.
- **Magic-link token abuse** → short TTL (e.g. 15 min), single-use, stored as a hash. Rate-limit the send endpoint per email address.
- **Passkey credential management** → users may lose access to their device. The presence of multiple auth methods (OAuth, magic link) ensures they can still recover access; passkeys are an enhancement, not a sole gate.

## Migration Plan

Greenfield: create `users`, `user_credentials`, `magic_link_tokens`, `sessions`, `boards`, `board_members` tables. No rollback of prior data needed. Deployment gate: at least one auth method must be configured (OAuth provider, or SMTP for magic link) for login to function.

## Resolved Questions

- **OAuth providers**: Generic OIDC only for the MVP — no provider-specific presets. Any standards-compliant provider is configured generically.
- **Instance super-admin**: Yes — a first-class instance-level super-administrator (designated by operator configuration) creates boards and manages global catalogs, distinct from per-board ADMIN.
- **Passkey registration gate**: Post-login only. Users cannot register a passkey without first authenticating via OAuth or magic link.
- **Session storage**: PostgreSQL (no Redis/in-memory store). Session table is the authority; the cookie holds only the opaque session ID.
