## 1. Data model & migrations

- [ ] 1.1 Create `users` table (id UUID PK, email unique, display_name, user_kind enum SHADOW/REGISTERED, is_active boolean, oauth_provider, oauth_provider_id, created_at)
- [ ] 1.2 Create `boards` table (id UUID PK, name, key_prefix unique, allow_public_creation boolean default false, current_ticket_sequence int default 0, created_at)
- [ ] 1.3 Create `board_members` table (board_id FK, user_id FK, role enum ADMIN/MODERATOR/MEMBER, composite PK)
- [ ] 1.4 Add indexes on `users.email`, `board_members.user_id`

## 2. Authentication (OAuth)

- [ ] 2.1 Add generic OIDC provider configuration (env-driven, ≥1 provider, multi-provider capable; no provider-specific presets)
- [ ] 2.2 Implement OAuth login flow → create or resolve REGISTERED user, establish session
- [ ] 2.3 Startup validation: warn/deny login when no provider configured
- [ ] 2.4 Implement claim-by-email: on OAuth login, upgrade matching SHADOW user in place (same UUID, set REGISTERED, attach provider identity)
- [ ] 2.5 Guard the claim path to only run for providers asserting verified email

## 3. Shadow users

- [ ] 3.1 Implement `findOrCreateShadowUser(email, name)` returning existing user (shadow or registered) or a new SHADOW user
- [ ] 3.2 Ensure shadow users cannot obtain a session outside a completed OAuth claim

## 4. Boards & membership

- [ ] 4.0 Implement instance super-admin designation (operator config / first-user bootstrap) and an authorization check for instance-level actions
- [ ] 4.1 Board creation endpoint (super-admin-only) with unique key_prefix validation; creator becomes ADMIN member
- [ ] 4.2 Membership management (add/remove/change-role) restricted to ADMIN
- [ ] 4.3 Authorization layer: resolve caller's role per board and enforce ADMIN/MODERATOR/MEMBER permissions
- [ ] 4.4 Board visibility filter: only members (or allowed public entry) can read a board's data

## 5. Ticket-key sequencing

- [ ] 5.1 Implement atomic ticket-key allocation via `UPDATE boards SET current_ticket_sequence = current_ticket_sequence + 1 ... RETURNING`
- [ ] 5.2 Format keys as `<KEY_PREFIX>-<N>`; verify uniqueness under concurrent creation

## 6. GDPR anonymization

- [ ] 6.1 Implement admin-only anonymize routine: placeholder display_name, clear/hash email, set is_active = false; keep authored rows intact
- [ ] 6.2 Cover both SHADOW (guest erasure) and REGISTERED users with the same routine
- [ ] 6.3 Reject anonymization requests from non-admins

## 7. Verification

- [ ] 7.1 Tests: OAuth new/returning login, claim-by-email (shadow→registered, already-registered)
- [ ] 7.2 Tests: role permission matrix and board visibility scoping
- [ ] 7.3 Tests: concurrent ticket-key uniqueness; anonymization preserves FKs and strips PII
