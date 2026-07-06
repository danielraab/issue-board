## Why

Users need to know when something relevant happens — they're assigned an issue, mentioned, or a watched issue changes — without being spammed. This change delivers the watch system, a channel-abstracted notification pipeline (in-app bell, email, PWA push, extensible to Teams/Slack later), and per-user control over which events fire on which channels. In-app notifications are always recorded; external channels are opt-in per event.

## What Changes

- Add **issue watching**: users can watch/unwatch issues to receive updates; watch membership also feeds the dashboard "watching" list.
- Add a **notification pipeline** driven by domain events. In-app notifications are always written (bell + notifications page); external channels dispatch based on user preferences.
- Add a **channel abstraction** (`NotificationChannel`): a pluggable interface with MVP implementations for email and PWA push; new channels (MS Teams, Slack, Discord) can be added without touching core logic.
- Add **per-user preferences**: a per-user × event-type × channel matrix controlling which channels fire for which events. In-app is always-on (not disableable).
- Add the **notification center**: a bell with an unread badge and a dedicated page with history and mark-as-read.
- Events covered: assigned to an issue, mentioned, watched issue updated, comment added on a watched issue.

## Capabilities

### New Capabilities
- `issue-watching`: watch/unwatch issues and resolve who should be notified for an issue event.
- `notification-delivery`: the event-driven pipeline, the always-on in-app record, the channel abstraction, and email/PWA implementations.
- `notification-preferences`: the per-user event×channel preference matrix and its enforcement.
- `notification-center`: the bell/unread badge, notification history page, and mark-as-read.

### Modified Capabilities
<!-- None. -->

## Impact

- Depends on `auth-users-boards` (users), `issues-core` (issues, assignment, dashboard "watching" list), and consumes events from `issues-core`/`comments-attachments`/`activity-tracker`.
- New tables: `issue_watchers`, `user_notification_settings`, `in_app_notifications`.
- New infrastructure interface `NotificationChannel` with email + PWA implementations; asynchronous dispatch.
- Provides the "watching" membership that `issues-core`'s dashboard reads.
