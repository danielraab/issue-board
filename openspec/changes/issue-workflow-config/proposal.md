## Why

Issue types (Bug, Task, …) and statuses (Backlog, In Progress, Done, …) recur across boards. Defining them per-board causes duplication ("Bug" in board A ≠ "Bug" in board B) and blocks cross-board reporting. This change makes types and statuses **global shared catalogs**, with each board activating a subset, ordering it, and constraining which type may hold which status — plus a per-board estimation unit. This is the configuration layer that issue creation and the workflow depend on.

## What Changes

- Add **global catalogs**: `global_issue_types` and `global_issue_statuses`, editable by administrators only. Statuses carry a `state` metatype (`OPEN` / `CLOSED`) for performant open/closed filtering independent of individual status names.
- Add **board-default flags**: each global type/status has `is_board_default`; when a new board is created, all defaults are copied in as its initial configuration.
- Add **per-board activation + ordering**: `board_issue_types` and `board_issue_statuses` select which globals apply to a board and set their `sort_order`.
- Add a **workflow matrix** (`board_workflow_matrix`): per board, defines which (type → status) combinations are legal. **Matrix wins** on creation: a new issue's initial status is the lowest-`sort_order` status that is legal for its type.
- Add a **configuration invariant**: every type activated on a board MUST map to at least one legal status; the system rejects configurations that leave a type with zero legal statuses.
- Add a **per-board estimation unit** setting (`STORY_POINTS` / `HOURS` / `DAYS`), chosen once per board (not per issue), so estimates are aggregatable.

## Capabilities

### New Capabilities
- `workflow-catalogs`: global shared issue-type and issue-status catalogs, including status `state` metatype and board-default flags, managed by admins.
- `board-workflow-config`: per-board activation/ordering of catalog entries, the workflow matrix and its invariants, board bootstrap from defaults, initial-status resolution, and the per-board estimation unit.

### Modified Capabilities
<!-- None. -->

## Impact

- Depends on `auth-users-boards` (boards, admin role, board creation hook).
- New tables: `global_issue_types`, `global_issue_statuses`, `board_issue_types`, `board_issue_statuses`, `board_workflow_matrix`, plus a per-board estimation-unit setting (column on `boards` or a small settings table).
- Board creation gains a bootstrap step that copies defaults.
- Provides the type/status/estimation contract consumed by `issues-core`.
