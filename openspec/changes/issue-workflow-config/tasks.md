## 1. Global catalog tables

- [ ] 1.1 Create `global_issue_types` (id UUID PK, name, is_board_default boolean)
- [ ] 1.2 Create `global_issue_statuses` (id UUID PK, name, state enum OPEN/CLOSED, is_board_default boolean)
- [ ] 1.3 Seed a sensible default set of types/statuses (with is_board_default and state values)

## 2. Per-board activation tables

- [ ] 2.1 Create `board_issue_types` (board_id FK, global_issue_type_id FK, sort_order int, composite PK)
- [ ] 2.2 Create `board_issue_statuses` (board_id FK, global_issue_status_id FK, sort_order int, composite PK)
- [ ] 2.3 Create `board_workflow_matrix` (board_id FK, global_issue_type_id FK, global_issue_status_id FK, composite PK)
- [ ] 2.4 Create `board_settings` table (1:1 with boards) and add estimation unit setting (STORY_POINTS/HOURS/DAYS)

## 3. Catalog management (admin)

- [ ] 3.1 CRUD for global types (guard: super-admin-only)
- [ ] 3.2 CRUD for global statuses incl. state metatype (guard: super-admin-only)
- [ ] 3.3 Guard against removing a global entry still referenced by a board/issue

## 4. Board configuration

- [ ] 4.1 Board bootstrap hook: on board creation, copy current is_board_default types/statuses into activation tables with default sort_order
- [ ] 4.2 Board-admin endpoints to activate/deactivate and reorder (sort_order) types and statuses
- [ ] 4.3 Board-admin endpoints to edit the workflow matrix
- [ ] 4.4 Board-admin endpoint to set the estimation unit

## 5. Workflow rules

- [ ] 5.1 Enforce matrix-save invariant: reject configs where any active type has zero legal statuses; report the unsatisfied type
- [ ] 5.2 Implement `resolveInitialStatus(board, type)` = lowest sort_order status legal for type per matrix
- [ ] 5.3 Enforce transition legality: reject setting an issue to a status not legal for its type (consumed by issues-core)

## 6. Verification

- [ ] 6.1 Tests: bootstrap copies defaults; later default changes don't mutate existing boards
- [ ] 6.2 Tests: invariant rejects zero-status types; initial-status resolution (matrix-wins edge case + simple case)
- [ ] 6.3 Tests: open/closed filtering by state metatype; estimation unit is board-wide with no per-issue override
