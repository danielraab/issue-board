## 1. Data model

- [ ] 1.1 Create board actions table (id, board_id FK, name, type enum WEBHOOK/EMAIL, config JSONB, permitted_roles)
- [ ] 1.2 Create `action_audit_logs` (id, board_id FK, issue_id FK, triggered_by FK, action_type, status enum SUCCESS/FAILED, response_log text nullable, triggered_at)

## 2. Action configuration

- [ ] 2.1 Admin-only CRUD for board actions (type-specific config incl. webhook payload template, permitted roles)
- [ ] 2.3 Encrypt action-config secrets at rest (app key); decrypt only at execution
- [ ] 2.2 Expose available actions on an issue filtered by the caller's role

## 3. Execution

- [ ] 3.1 Manual trigger endpoint with role-gate check against permitted_roles
- [ ] 3.2 Webhook handler: render per-action payload template with issue fields; outbound HTTP POST with timeout + target validation (block internal ranges / SSRF)
- [ ] 3.3 Email handler: send via the notifications email transport
- [ ] 3.4 Emit `ACTION_TRIGGERED` event for the activity tracker

## 4. Audit logging

- [ ] 4.1 Write one append-only audit row per execution with outcome (SUCCESS/FAILED + detail)
- [ ] 4.2 Avoid logging secrets into response_log
- [ ] 4.3 Admin-only audit log view per board

## 5. Verification

- [ ] 5.1 Tests: role gating (permitted triggers, non-permitted denied); no automatic execution on field changes
- [ ] 5.2 Tests: webhook success/failure logged with detail; append-only enforced
- [ ] 5.3 Tests: ACTION_TRIGGERED reaches activity tracker; SSRF/internal-target rejection
