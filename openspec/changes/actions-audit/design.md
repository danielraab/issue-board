## Context

Builds on `auth-users-boards` (boards/roles), `issues-core` (issues), and `activity-tracker` (emits `ACTION_TRIGGERED`). The MVP scope is deliberately narrow: manual triggers only, role-gated, fully logged. Automatic/event-based triggering is explicitly deferred.

## Goals / Non-Goals

**Goals:**
- Per-board configurable actions (webhook, email) with per-action role permissions.
- Manual, role-gated execution from an issue.
- Tamper-evident, append-only audit of every execution.
- Activity-log integration via `ACTION_TRIGGERED`.

**Non-Goals:**
- Automatic triggering on status change or other events (future).
- A general workflow-automation engine.
- Retry/queue guarantees beyond basic outcome logging (can be added later).

## Decisions

**Action config per board with a typed shape.** An action row: board_id, name, type (`WEBHOOK`/`EMAIL`), config (JSONB for type-specific fields like URL, recipient list, and — for webhooks — a payload template), and permitted_roles (set). Rationale: JSONB config avoids a table per action type while keeping strongly-typed execution in code. New action types add a handler + a config shape without schema churn.

**Webhook payload is templated per action.** Each webhook action carries a payload template with issue-field placeholders, rendered against the triggering issue at execution time. Rationale: different target systems (OpenProject, generic webhooks) expect different shapes; a fixed payload would force downstream adapters. Trade-off: more config surface and template validation now, but avoids re-work when integrating varied targets. Placeholders are restricted to issue fields to bound the template surface.

**Action-config secrets encrypted at rest.** Secrets in webhook config (auth headers, tokens) are stored encrypted with an application key and decrypted only at execution; they are never written into the audit `response_log`. Rationale: keeps self-hosting dependency-free (no external secret store required) while protecting secrets in the DB. Alternative (external secret store like Vault) rejected for the MVP as it adds a hard operational dependency that complicates simple self-hosting.

**Manual-only execution.** Triggering is an explicit user action on an issue; no event subscriptions fire actions. Rationale: matches the MVP requirement and avoids the complexity/foot-guns of automatic external calls. The architecture leaves room to add event-driven triggers later without changing the execution/audit core.

**Role gating reuses `board-membership`.** Each action carries a permitted-roles set; the trigger endpoint checks the caller's board role against it. No action-specific ACL model.

**Append-only `action_audit_logs`.** Columns: id, board_id, issue_id, triggered_by, action_type, status (`SUCCESS`/`FAILED`), response_log (nullable text), triggered_at. Write one row per execution attempt, outcome included. Rationale: accountability for outbound side effects; must not be editable. Distinct from the per-issue activity tracker (which gets a lightweight `ACTION_TRIGGERED` entry referencing this record) — the audit log is the authoritative execution record, the activity entry is the in-context breadcrumb.

**Synchronous execute-then-log for the MVP.** Execute the webhook/email, capture outcome, write the audit row. Rationale: simplest correct behavior; the user sees success/failure. If outbound latency becomes a problem, move to async with a pending→resolved audit state later.

## Risks / Trade-offs

- **Outbound webhook to untrusted/internal URLs (SSRF)** → validate/allowlist targets, block internal address ranges; important since admins configure arbitrary URLs.
- **Slow/hanging webhook endpoints** → enforce timeouts; synchronous execution means a slow target blocks the triggering request (bounded by timeout). Async is the escape hatch if needed.
- **Secret handling in action config** (auth headers/tokens for webhooks) → store securely; avoid logging secrets into the audit `response_log`.
- **Partial failure semantics** → each execution is one audit row; no automatic retry in MVP (user can re-trigger).

## Migration Plan

Greenfield tables for action configuration and `action_audit_logs`. Reuse the notifications email transport for email actions. Add outbound HTTP client with timeouts and target validation. No rollback concerns.

## Resolved Questions

- **Secrets storage**: Encrypted at rest in the action config (application key), decrypted only at execution, never logged to `response_log`. No external secret store dependency for the MVP.
- **Webhook payload**: Templated per action with issue-field placeholders, rendered against the triggering issue — not a single fixed schema.
