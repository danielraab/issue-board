## Why

The issue board is a self-hostable, open-source tool where everything else (boards, issues, comments, notifications) hangs off two foundations: who a user is and what board they belong to. Before any issue features can exist, the system needs multi-method authentication, guest ("shadow") users for login-free submissions, a per-board role model, and a GDPR-compliant deletion story. This change establishes that foundation.

## What Changes

- Add **multi-method authentication**: users can log in via (a) generic OpenID Connect / OAuth 2.0 (any standards-compliant provider), (b) email magic link (one-time token sent by email), or (c) passkey (WebAuthn/FIDO2 device credential). All three methods are anchored to the same email address; a single account can have credentials for all three. No local password store.
- Add **passkey hint**: after a user's first magic-link login the app prompts them to register a passkey for faster future logins. The hint is dismissable and does not reappear once dismissed or a passkey is registered.
- Add an **instance super-administrator** role, distinct from per-board ADMIN: it bootstraps the instance by creating boards and managing the global type/status catalogs.
- Add **shadow users**: when a board allows login-free issue creation, submitting a name + email creates (or reuses) a persistent shadow account referenced as the creator. Shadow accounts cannot log in until claimed.
- Add **shadow-user claiming**: when someone logs in (via any method) with an email that matches an existing shadow account, that account is upgraded in place (same UUID), so all previously created issues/comments transfer automatically.
- Add **boards**: an admin-created board with a name, a `key_prefix` for ticket keys (e.g. `PROJ`), an `allow_public_creation` toggle, and a per-board monotonic ticket sequence counter.
- Add a **per-board role model** with three roles: `ADMIN`, `MODERATOR`, `MEMBER`, mapped through a `board_members` join table. Roles are scoped to a single board.
- Add **GDPR anonymization** (admin-only): deleting a user anonymizes rather than hard-deletes, preserving referential integrity of their issues/comments. Works for both registered and shadow users.
- Distinguish `SHADOW` vs `REGISTERED` accounts explicitly via `user_kind`, separate from the `is_active` anonymization flag.

## Capabilities

### New Capabilities
- `user-accounts`: OAuth/OIDC login, magic-link login, passkey (WebAuthn) registration and login, shadow users, claim-by-email conversion, and GDPR anonymization of user data.
- `boards`: board creation and configuration (key prefix, public-creation toggle, ticket-key sequencing).
- `board-membership`: per-board roles (ADMIN/MODERATOR/MEMBER) and the permissions each role grants.

### Modified Capabilities
<!-- None: this is the foundational change; no existing specs. -->

## Impact

- New database tables: `users`, `user_credentials`, `magic_link_tokens`, `sessions`, `boards`, `board_members`.
- New authentication layer (OAuth, magic link, WebAuthn) with server-side sessions stored in PostgreSQL; session ID travels only in an httpOnly secure cookie.
- Establishes the identity and authorization primitives that every later change (issues, comments, notifications, actions) depends on.
- Introduces the `key_prefix` + ticket-sequence mechanism later consumed by issue creation.
