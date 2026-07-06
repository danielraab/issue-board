## 1. Data model

- [ ] 1.1 Create `issues` table (id, board_id, ticket_key, title, description, type_id, status_id, priority enum, creator_id, assignee_id nullable, estimation_value numeric nullable, parent_id nullable self-FK, custom_sort_order int nullable, created_at, updated_at)
- [ ] 1.2 Create `issue_tags` table (issue_id FK, tag_name, sort_order, composite PK)
- [ ] 1.3 Add indexes: ticket_key, board_id, assignee_id, parent_id, issue_tags(tag_name), issue_tags(issue_id)

## 2. Issue creation & editing

- [ ] 2.1 Member creation: require explicit type, generate ticket key (per-board sequence), resolve initial status via workflow-config
- [ ] 2.2 Guest creation: gated by allow_public_creation; findOrCreateShadowUser as creator; resolve initial status
- [ ] 2.3 Inline field editing (status, assignee, priority, estimate, tags) without full reload
- [ ] 2.4 Enforce transition legality against the workflow matrix on status change
- [ ] 2.5 Support custom_sort_order set/update for manual ranking

## 3. Tags

- [ ] 3.1 Attach/detach free-form tags with auto sort_order
- [ ] 3.2 Tag autocomplete from existing tags (DISTINCT tag_name)
- [ ] 3.3 Tag filter in list and dashboard

## 4. Hierarchy

- [ ] 4.1 Set/clear parent_id (allow cross-board)
- [ ] 4.2 Cycle prevention: walk prospective ancestry chain, reject self-reference and indirect cycles
- [ ] 4.3 Children listing and parent lookup (recursive CTE for subtree reads), with per-issue visibility enforcement

## 5. List view & dashboard

- [ ] 5.1 Paginated list query (keyset/cursor, per-sort cursor tuple) with composable filters
- [ ] 5.2 Quick filters: open/closed via status state metatype, assigned-to-me, status, type, priority, tag (combinable)
- [ ] 5.3 Full-text search over title/description (PostgreSQL FTS)
- [ ] 5.4 Sorting by created_at, updated_at, custom_sort_order
- [ ] 5.5 Dashboard: accessible boards + cross-board assigned-to-me + watching (open-only via state metatype)

## 6. Issue linking

- [ ] 6.1 Detect `#[A-Z]+-[0-9]+` in description/comment rendering and resolve to internal issue routes
- [ ] 6.2 Graceful handling of unresolved references (raw text, no dead link)

## 7. Verification

- [ ] 7.1 Tests: member + guest creation, type-required, initial-status resolution, transition legality
- [ ] 7.2 Tests: cycle prevention (self + indirect), cross-board links, subtree visibility
- [ ] 7.3 Tests: combined filters, open/closed by state, pagination bounds, tag search, issue-link rendering
