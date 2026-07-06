## Why

Teams need to see what happened to an issue and when. A per-issue activity tracker gives a complete, chronological audit trail — field changes (old → new), attachment add/remove, comment added, and manually triggered actions — each stamped with actor and time. It also becomes the source that in-app notifications reference.

## What Changes

- Add a per-issue **activity log**: an append-only, chronological record visible on the issue.
- Record events: issue created, field changed (with old and new value), attachment added/removed, comment added, and manual action triggered (referencing the action audit log).
- Each entry stores actor (including shadow users for guest changes), a timestamp with timezone, an activity type, and a flexible payload capturing the change detail.
- Populate the log **asynchronously via domain events** so issue edits stay fast and logging is decoupled from business logic.

## Capabilities

### New Capabilities
- `activity-tracker`: the per-issue chronological activity log — recorded events, entry metadata, and asynchronous event-driven population.

### Modified Capabilities
<!-- None. -->

## Impact

- Depends on `auth-users-boards` (actors), `issues-core` (issues + field changes), and consumes events emitted by `comments-attachments` (comment/attachment) and later `actions-audit` (action triggered).
- New table: `issue_activities`.
- The activity entries are referenced by `notifications` (in-app notifications point at a triggering activity).
