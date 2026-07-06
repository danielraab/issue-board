## Why

Boards need to push issues into external systems or notify people on demand — e.g. replicate an issue to OpenProject via webhook, or send an email. For the MVP these "actions" are triggered manually from an issue, gated by role, and every execution is logged tamper-evidently for accountability.

## What Changes

- Add **actions**: board-configured operations of a type (e.g. webhook, email) that can be triggered manually from an issue. Board admins configure which actions exist and which roles may trigger each.
- Add **manual triggering**: a user with a permitted role triggers an action on an issue; the system executes it (webhook HTTP POST with a per-action templated payload, or email send). No automatic/status-based triggering in the MVP.
- Add **role gating**: each action defines which roles (ADMIN/MODERATOR/MEMBER) may trigger it; others are denied.
- Add an **action audit log**: every execution is recorded append-only with who, when, which action, on which issue, outcome (success/failure), and response detail on failure.
- Emit an `ACTION_TRIGGERED` event so the activity tracker records the trigger on the issue.

## Capabilities

### New Capabilities
- `actions`: board-level action configuration, role-gated manual triggering, and execution (webhook/email).
- `action-audit-log`: append-only logging of every action execution and its outcome.

### Modified Capabilities
<!-- None. -->

## Impact

- Depends on `auth-users-boards` (boards, roles), `issues-core` (issues), and integrates with `activity-tracker` (emits `ACTION_TRIGGERED`).
- New tables: action configuration (per board) and `action_audit_logs`.
- New REST integration for outbound webhooks; email via the same transport used by notifications.
