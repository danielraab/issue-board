## Context

Builds on `auth-users-boards` and `issues-core`, and rides the same domain-event bus as `activity-tracker`. The requirement is explicit that in-app is always recorded while external channels are user-controlled per event, and that channels are abstracted for future additions (MS Teams et al.).

## Goals / Non-Goals

**Goals:**
- Watch system feeding both notifications and the dashboard "watching" list.
- Event-driven, async dispatch with an always-on in-app record.
- Pluggable `NotificationChannel` (email, PWA now; extensible later).
- Per-user event×channel preference matrix with in-app forced on.
- Bell/unread badge + history page + mark-as-read.

**Non-Goals:**
- The events themselves (emitted by `issues-core`/`comments-attachments`); this change consumes them.
- Real-time websocket delivery (nice-to-have, not required) — unread count can be polled.

## Decisions

**Three tables.** `issue_watchers(issue_id, user_id)`; `user_notification_settings(user_id, event_type, channel_type, is_enabled)` composite PK; `in_app_notifications(id, user_id, issue_id, trigger_activity_id, is_read)`. In-app notifications reference an `issue_activities` entry so the bell links to concrete context.

**`channel_type` is a string, `event_type` is bounded.** `channel_type` stays a varchar so a new channel implementation registers without a migration — consistent with the pluggable interface. `event_type` is a bounded set (`ISSUE_ASSIGNED`, `USER_MENTIONED`, `ISSUE_UPDATED_WATCHED`, `COMMENT_ADDED_WATCHED`); adding an event is a deliberate product change and can carry a migration. This asymmetry is intentional (contributors add channels freely; events are curated).

**In-app is forced on at the app layer, not encoded per-row.** The preference matrix governs external channels only; the dispatcher always writes the in-app record first, then consults preferences for external channels. Rationale: keeps the always-on guarantee a code invariant rather than something a bad row could switch off. The UI presents in-app as a non-toggleable column.

**Async dispatch via the shared transactional outbox.** One domain event, committed to the outbox with its mutation, fans out to the activity consumer and the notification consumer. The notification consumer resolves recipients (assignee / mentioned / watchers), writes in-app records, then hands external sends to channel implementations on a worker pool. Rationale: keeps mutations fast, and at-least-once outbox delivery means a crash can't silently drop a notification. The consumer must be idempotent (dedupe on event id) so redelivery doesn't double-notify.

**Default preferences: personal events loud, watched events quiet.** New users default to email + PWA enabled for `ISSUE_ASSIGNED` and `USER_MENTIONED`, and in-app only (no external) for `ISSUE_UPDATED_WATCHED` and `COMMENT_ADDED_WATCHED`. Rationale: things aimed *at you* warrant a push; ambient updates on things you watch would otherwise become spam. In-app is always on regardless.

**PWA push subscriptions in their own table.** Endpoint + keys per user (a user may have several devices). Separate from `user_notification_settings`, which is preferences, not transport state.

**Recipient resolution centralized.** A single resolver maps (event, issue) → recipients, so channels and preferences apply uniformly. De-duplicate recipients (e.g. an assignee who is also a watcher) to one notification per event.

## Risks / Trade-offs

- **Notification spam** → the per-event×channel matrix plus in-app-only default for noisy events is the primary defense; sensible defaults matter.
- **PWA push complexity** (service worker, VAPID keys, subscription storage) → the largest implementation risk; email is the simpler fallback. Subscriptions need their own storage (implied by the PWA channel).
- **Event loss / at-least-once** → handled by the shared transactional outbox (same as `activity-tracker`); the notification consumer is idempotent to tolerate redelivery.
- **Duplicate notifications** → dedupe recipients per event; ensure a single event doesn't produce multiple in-app rows for the same user.
- **Unread count freshness without real-time** → poll on an interval for MVP; websockets later.

## Migration Plan

Greenfield tables `issue_watchers`, `user_notification_settings`, `in_app_notifications`. Seed default preferences per user (or resolve defaults at read time). Configure email transport and PWA/VAPID keys. No rollback concerns.

## Resolved Questions

- **PWA subscriptions**: Own table (endpoint + keys, multiple per user), separate from preferences.
- **Default preferences**: `ISSUE_ASSIGNED` and `USER_MENTIONED` → email + PWA on; `ISSUE_UPDATED_WATCHED` and `COMMENT_ADDED_WATCHED` → in-app only. In-app always on.
- **Delivery guarantee**: Shared transactional outbox, at-least-once, idempotent consumer.
