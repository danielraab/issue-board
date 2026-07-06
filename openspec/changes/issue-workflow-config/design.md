## Context

Builds on `auth-users-boards`. Types and statuses were originally sketched per-board; this change pivots them to global shared catalogs with per-board activation, matching how mature trackers (Jira/Linear/GitLab) model shared enums. It also resolves two contradictions surfaced during requirements review: how the workflow matrix interacts with initial-status selection, and where the estimation unit lives.

## Goals / Non-Goals

**Goals:**
- Single source of truth for type/status names → cross-board reporting works because a "Bug" is the same global id everywhere.
- Per-board activation, ordering, workflow matrix, and estimation unit.
- Deterministic, contradiction-free initial-status rule.
- Zero-setup new boards via defaults bootstrap.

**Non-Goals:**
- Issue creation/editing itself (see `issues-core`) — this change only defines the configuration it reads.
- Per-issue estimation units (explicitly rejected).
- Rich per-status transition hooks/automation (that's `actions-audit`).

## Decisions

**Global catalogs + per-board join tables.** `global_issue_types` / `global_issue_statuses` hold canonical entries; `board_issue_types(board_id, global_issue_type_id, sort_order)` and `board_issue_statuses(board_id, global_issue_status_id, sort_order)` activate and order them. Rationale: eliminates duplicate strings and enables `WHERE type_id = X` reporting across boards. Alternative (per-board type rows) rejected for duplication and un-joinable reporting.

**Status `state` metatype (OPEN/CLOSED).** Stored on the global status, not derived from names. Rationale: "show all open issues" becomes `WHERE state = 'OPEN'`, stable regardless of how many custom statuses exist. This is the key that makes the cross-board dashboard (`issues-core`) performant.

**Matrix wins on creation.** Decided during review. Initial status = lowest `sort_order` among statuses legal for the chosen type. This required the companion invariant below. Alternative considered: "matrix only governs transitions, any active status legal at creation" — rejected because the user chose matrix-authoritative behavior; it's stricter and keeps creation consistent with transitions.

**Invariant: every active type has ≥1 legal status.** Enforced at matrix-save time, not at issue-create time. Rationale: fail loudly at configuration, not later when a user is blocked mid-creation. Without it, "matrix wins" can dead-end a type with no assignable initial status.

**Estimation unit per board.** A board-level setting (column on `boards` or a 1:1 settings row), value in `{STORY_POINTS, HOURS, DAYS}`. Rationale: same logic that made types/statuses board-scoped catalogs — mixing units within a board makes sums meaningless ("3 points + 5 hours"). Per-issue only stores the numeric value.

**Bootstrap copies defaults at board creation.** A hook on board creation snapshots current `is_board_default` entries into the board's activation tables. Rationale: defaults are a template, not a live link — later changes to global defaults must not silently mutate existing boards.

## Risks / Trade-offs

- **Deleting/deactivating a global entry still referenced by boards or issues** → guard with referential checks or soft-deactivation; a global type/status in use must not vanish. Detailed enforcement lands with `issues-core` FKs.
- **Matrix editing that would strip the last status from a type** → blocked by the invariant, but the admin UI must surface *which* type is unsatisfied to be usable.
- **Changing estimation unit after estimates exist** → values are not auto-converted; the number is simply reinterpreted. Documented; acceptable for MVP.
- **Bootstrap snapshot drift** → boards created before a default changes won't reflect it. Intended (template semantics), but worth noting to operators.

## Migration Plan

Greenfield tables. Seed an initial set of global types/statuses with sensible `is_board_default` and `state` values so the first board is usable. No rollback concerns.

## Resolved Questions

- **Estimation-unit storage**: A dedicated `board_settings` table (1:1 with `boards`), not a column on `boards`. Rationale: later changes add more per-board settings; a settings table avoids repeatedly widening `boards`.
- **Global catalog ownership**: Managed by the instance super-administrator (from `auth-users-boards`), not board admins — global catalogs are instance-wide, not board-scoped.
