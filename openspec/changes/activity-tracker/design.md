## Context

Builds on `issues-core`; consumes events from `comments-attachments` and `actions-audit`. The requirements call for an event-driven system where an issue change emits a domain event that multiple consumers handle independently — the activity logger is one such consumer (notifications is another).

## Goals / Non-Goals

**Goals:**
- Complete, chronological, append-only per-issue audit trail.
- Capture old→new for field changes; attribute every entry to an actor and timestamp.
- Decouple logging from the edit path via async event consumption.
- Provide entries that `notifications` can reference.

**Non-Goals:**
- Sending notifications (separate consumer/change).
- A global cross-issue audit view (the action audit log in `actions-audit` covers action executions; this is per-issue).
- Editing/redaction of history (append-only by design; GDPR anonymization operates on the referenced user, not by rewriting entries).

## Decisions

**Single `issue_activities` table with a JSONB payload.** Columns: id, issue_id (indexed), actor_id, activity_type (e.g. `ISSUE_CREATED`, `FIELD_CHANGED`, `ATTACHMENT_ADDED`, `COMMENT_ADDED`, `ACTION_TRIGGERED`), payload JSONB (`{"field": "...", "old": "...", "new": "..."}`), created_at (timestamptz). Rationale: heterogeneous event shapes fit a flexible payload without schema churn as new issue fields appear. `activity_type` is a string (not a DB enum) so new event kinds don't require a migration.

**Async consumer over a transactional outbox.** The issue/comment/action services record domain events into an outbox table within the same DB transaction as the mutation; a relay dispatches them to consumers, one of which writes activity entries. Rationale: keeps the user-facing mutation fast *and* guarantees at-least-once delivery — an activity entry is never silently lost by a crash between mutation and consume. The same outbox feeds notifications, so one recorded event fans out to both consumers. Consumers must be idempotent (dedupe on event id) since at-least-once can redeliver.

**Append-only.** No update/delete API for entries. Rationale: an audit trail that can be edited isn't an audit trail. GDPR erasure is handled by anonymizing the referenced user record (from `auth-users-boards`), which naturally propagates since entries reference `actor_id`, not a copied name.

**Actor may be a shadow user.** `actor_id` FKs `users`, which includes shadow accounts, so guest-originated changes are attributable without a special case.

## Risks / Trade-offs

- **Event loss** → mitigated by the transactional outbox (events committed atomically with the mutation, relayed at-least-once). Consumers must be idempotent to tolerate redelivery.
- **Payload drift** (JSONB shapes vary by type) → document the payload schema per `activity_type`; readers must tolerate missing keys.
- **Volume** on busy issues → index on `issue_id`; paginate the activity view like the issue list.
- **Ordering** under async writes → order by `created_at` captured at event time (event carries the timestamp), not consumer write time.

## Migration Plan

Greenfield table `issue_activities` with index on `issue_id`. Wire the domain-event consumer. No rollback concerns.

## Resolved Questions

- **Delivery guarantee**: Transactional outbox from the MVP (not best-effort). Events are committed atomically with the mutation and relayed at-least-once, so the audit trail is complete. Consumers are idempotent.
