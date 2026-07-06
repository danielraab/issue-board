## 1. Data model

- [ ] 1.1 Create `issue_activities` table (id, issue_id FK indexed, actor_id FK, activity_type varchar, payload JSONB, created_at timestamptz)

## 2. Event capture

- [ ] 2.0 Create shared `event_outbox` table and relay/dispatcher (events written in the mutation's transaction, relayed at-least-once); consumers idempotent on event id
- [ ] 2.1 Define/emit domain events for issue creation and field changes (carry old→new and event timestamp)
- [ ] 2.2 Consume `COMMENT_ADDED` and attachment add/remove events from comments-attachments
- [ ] 2.3 Consume `ACTION_TRIGGERED` events from actions-audit (reference the audit record)

## 3. Activity logging

- [ ] 3.1 Implement async consumer that writes activity entries from events
- [ ] 3.2 Populate payload per activity_type (document payload schema per type)
- [ ] 3.3 Attribute actor (including shadow users); use event timestamp for ordering

## 4. Read & display

- [ ] 4.1 Query activity entries per issue, chronological, paginated
- [ ] 4.2 Enforce append-only (no edit/delete API for entries)

## 5. Verification

- [ ] 5.1 Tests: field change records old/new; guest change attributed to shadow user
- [ ] 5.2 Tests: edit path not blocked by logging; entries appear after async write
- [ ] 5.3 Tests: action trigger entry references audit record; append-only enforced
