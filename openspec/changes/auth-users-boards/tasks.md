## 1. Data model & migrations

- [ ] 1.1 Create `users` table (id UUID PK, email unique, display_name, user_kind enum SHADOW/REGISTERED, is_active boolean, passkey_hint_dismissed_at timestamptz nullable, created_at)
- [ ] 1.2 Create `user_credentials` table (id UUID PK, user_id FK, method enum OAUTH/PASSKEY, provider text nullable, subject text nullable, credential_id bytea nullable, public_key bytea nullable, sign_count bigint nullable, created_at); unique (user_id, method, provider, subject) for OAuth; unique (user_id, credential_id) for passkey
- [ ] 1.3 Create `magic_link_tokens` table (token text PK [store hashed], user_id FK, expires_at timestamptz, used_at timestamptz nullable)
- [ ] 1.4 Create `sessions` table (id UUID PK, user_id FK, expires_at timestamptz, created_at timestamptz)
- [ ] 1.5 Create `boards` table (id UUID PK, name, key_prefix unique, allow_public_creation boolean default false, current_ticket_sequence int default 0, created_at)
- [ ] 1.6 Create `board_members` table (board_id FK, user_id FK, role enum ADMIN/MODERATOR/MEMBER, composite PK)
- [ ] 1.7 Add indexes on `users.email`, `user_credentials.user_id`, `magic_link_tokens.user_id`, `sessions.user_id`, `board_members.user_id`

## 2. Session management

- [ ] 2.1 Implement session creation helper: insert row, set httpOnly + Secure + SameSite=Lax cookie with session ID
- [ ] 2.2 Implement Gin auth middleware: read cookie → load session (reject expired) → attach resolved user to context
- [ ] 2.3 Implement logout: delete session row, clear cookie

## 3. Authentication — OAuth/OIDC

- [ ] 3.1 Add generic OIDC provider configuration (env-driven, ≥1 provider, multi-provider capable; no provider-specific presets)
- [ ] 3.2 Implement OAuth login flow → upsert `user_credentials` (OAUTH, provider, subject), upsert `users`, create session
- [ ] 3.3 Startup validation: warn/deny login when no auth method is configured
- [ ] 3.4 Implement claim-by-email: on any login, upgrade matching SHADOW user in place (same UUID, set REGISTERED)
- [ ] 3.5 Guard the OAuth claim path to only run for providers asserting verified email

## 4. Authentication — Magic link

- [ ] 4.1 Implement magic-link send: validate email, upsert user (SHADOW or existing), mint token (random, store hashed), send email with link; rate-limit sends per email address
- [ ] 4.2 Implement magic-link verify: validate token (not expired, not used), mark used, upsert user to REGISTERED, run claim-by-email, create session
- [ ] 4.3 Token TTL: 15 minutes; single-use enforced via `used_at`

## 5. Authentication — Passkeys (WebAuthn)

- [ ] 5.1 Integrate `go-webauthn/webauthn`; configure relying party (origin, display name) via env
- [ ] 5.2 Implement registration begin: require authenticated session; generate and return WebAuthn challenge
- [ ] 5.3 Implement registration finish: verify attestation, store credential in `user_credentials` (PASSKEY, credential_id, public_key, sign_count=0)
- [ ] 5.4 Implement authentication begin: generate challenge (no session required)
- [ ] 5.5 Implement authentication finish: verify assertion against stored credential, update sign_count, run claim-by-email, create session
- [ ] 5.6 Passkey hint: after first magic-link login, return `passkey_hint: true` on the `/api/me` response until the user has a passkey credential or has dismissed the hint; implement dismiss endpoint (sets `passkey_hint_dismissed_at`)

## 6. Shadow users

- [ ] 6.1 Implement `findOrCreateShadowUser(email, name)` returning existing user (shadow or registered) or a new SHADOW user
- [ ] 6.2 Ensure shadow users cannot obtain a session outside a completed auth flow (OAuth, magic link, or passkey)

## 7. Boards & membership

- [ ] 7.1 Implement instance super-admin designation (operator config / first-user bootstrap) and an authorization check for instance-level actions
- [ ] 7.2 Board creation endpoint (super-admin-only) with unique key_prefix validation; creator becomes ADMIN member
- [ ] 7.3 Membership management (add/remove/change-role) restricted to ADMIN
- [ ] 7.4 Authorization layer: resolve caller's role per board and enforce ADMIN/MODERATOR/MEMBER permissions
- [ ] 7.5 Board visibility filter: only members (or allowed public entry) can read a board's data

## 8. Ticket-key sequencing

- [ ] 8.1 Implement atomic ticket-key allocation via `UPDATE boards SET current_ticket_sequence = current_ticket_sequence + 1 WHERE id = $1 RETURNING current_ticket_sequence`
- [ ] 8.2 Format keys as `<KEY_PREFIX>-<N>`; verify uniqueness under concurrent creation

## 9. GDPR anonymization

- [ ] 9.1 Implement admin-only anonymize routine: placeholder display_name, clear/hash email, set is_active = false; keep authored rows intact
- [ ] 9.2 Cascade anonymization to `user_credentials` (delete rows) and `sessions` (delete rows) for the anonymized user
- [ ] 9.3 Cover both SHADOW (guest erasure) and REGISTERED users with the same routine
- [ ] 9.4 Reject anonymization requests from non-admins

## 10. Verification

- [ ] 10.1 Tests: OAuth new/returning login, claim-by-email (shadow→registered, already-registered)
- [ ] 10.2 Tests: magic-link send, verify (valid/expired/reused token), claim-by-email via magic link
- [ ] 10.3 Tests: passkey registration requires authenticated session; passkey login flow; sign_count update
- [ ] 10.4 Tests: passkey hint appears after first magic-link login; disappears after registration or dismissal
- [ ] 10.5 Tests: role permission matrix and board visibility scoping
- [ ] 10.6 Tests: concurrent ticket-key uniqueness; anonymization preserves FKs, strips PII, and invalidates credentials/sessions
