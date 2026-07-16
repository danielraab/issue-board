## 1. Data model

- [ ] 1.1 Create `issue_watchers` (issue_id FK, user_id FK, composite PK)
- [ ] 1.2 Create `user_notification_settings` (user_id FK, event_type enum, channel_type varchar, is_enabled boolean, composite PK)
- [ ] 1.3 Create `in_app_notifications` (id, user_id FK indexed, issue_id FK, trigger_activity_id FK, is_read boolean default false, created_at)
- [ ] 1.4 Add PWA push subscription storage (endpoint, keys) per user

## 2. Watching

- [ ] 2.1 Watch/unwatch endpoints; query watchers per issue and watched issues per user
- [ ] 2.2 Expose watched-issues list for the issues-core dashboard aggregation

## 3. Channel abstraction

- [ ] 3.1 Define `NotificationChannel` interface (channelType + send)
- [ ] 3.2 Implement email channel
- [ ] 3.3 Implement PWA push channel (service worker, VAPID, subscriptions)
- [ ] 3.4 Channel registry pattern: channels register at startup; addable without core changes

## 4. Dispatch pipeline

- [ ] 4.1 Consume domain events from the shared outbox (assigned, mentioned, watched updated, watched comment); idempotent on event id
- [ ] 4.2 Recipient resolver (assignee / mentioned / watchers) with de-duplication
- [ ] 4.3 Always write in-app record first; then dispatch external channels per preferences (async worker pool)

## 5. Preferences

- [ ] 5.1 Preference matrix storage + defaults (assigned/mentioned → email+PWA; watched-updated/watched-comment → in-app only); in-app forced on at app layer
- [ ] 5.2 Preference read/edit endpoints for the profile settings matrix

## 6. Notification center

- [ ] 6.1 Unread count endpoint (bell badge)
- [ ] 6.2 History list (reverse-chronological, linking issue + triggering activity)
- [ ] 6.3 Mark-as-read (single + bulk) updating unread count

## 7. Verification

- [ ] 7.1 Tests: recipient resolution + dedupe; in-app always written even with externals off
- [ ] 7.2 Tests: preference matrix suppresses/permits external channels; in-app cannot be disabled
- [ ] 7.3 Tests: unread count and mark-as-read (single/bulk); watch feeds dashboard
