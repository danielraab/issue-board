## Context

Builds on `auth-users-boards` and `issue-workflow-config`. The MVP deliberately drops Kanban/drag-and-drop in favor of a fast, filterable list with inline editing — so list performance and quick-edit ergonomics are the design center of gravity, not a board canvas.

## Goals / Non-Goals

**Goals:**
- Issue CRUD for members and guests, always workflow-valid.
- A list view that stays fast at thousands of issues (paginated, indexed filters).
- Free-form tags with cheap search and autocomplete.
- Unlimited-depth, cross-board hierarchy that can never form a cycle.
- Cross-board dashboard aggregations.

**Non-Goals:**
- Comments, attachments, activity log, notifications, actions (separate changes). Watch data is *consumed* here but *owned* by `notifications`.
- Real-time collaborative updates.

## Decisions

**Tags as a relational table, not JSONB.** `issue_tags(issue_id, tag_name, sort_order)` with composite PK. Decided during review over a JSONB array. Rationale: cheap tag autocomplete (`SELECT DISTINCT tag_name`), cheap rename/merge, straightforward indexed filtering, and an explicit `sort_order` column for render order. JSONB's `@>` filter was the only ergonomic win and it's outweighed. Index `tag_name` for filter/search and `issue_id` for per-issue lookup.

**Hierarchy: unlimited depth, cross-board, adjacency list + runtime cycle check.** `parent_id` self-FK (nullable), indexed. Decided during review (overrides Gemini's "one level, same board"). Because depth is unlimited and links can cross boards, a simple `id != parent_id` check is insufficient — before persisting a parent assignment, walk the prospective ancestry chain and reject if the child appears in it. Options for subtree reads: recursive CTE (`WITH RECURSIVE`) on demand. Materialized-path/closure-table considered but rejected as premature; adjacency list + on-write cycle check + recursive CTE reads is adequate for MVP scale. Cross-board links mean subtree queries can span boards — acceptable, but authorization must still be enforced per issue when rendering.

**Initial status & transition legality delegated to `issue-workflow-config`.** Issue creation calls `resolveInitialStatus(board, type)`; edits call the transition-legality check. This change does not re-implement workflow rules, only consumes them.

**Guest creation reuses shadow-user machinery from `auth-users-boards`.** Creation path branches on authentication: authenticated → creator is the member; guest → `findOrCreateShadowUser(email, name)`.

**List query design.** Single parameterized, paginated query with composable `WHERE` clauses for the quick filters; open/closed uses the status `state` metatype join (not name matching). Full-text search starts with PostgreSQL's built-in text search over title/description. Pagination is **keyset/cursor-based** (keyed on the active sort field + issue id) — chosen over offset for stable, performant deep paging on large boards; each sort option defines its cursor tuple.

**Issue linking is a render-time concern.** `#[A-Z]+-[0-9]+` detected by the Markdown renderer and resolved to internal routes. No link table is stored for the MVP (references are derived from text), keeping description edits free of side effects. If back-reference queries ("what links here") become a requirement, a derived link index can be added later.

## Risks / Trade-offs

- **Deep/large subtrees via recursive CTE** → could be costly for pathological trees; acceptable at MVP scale, revisit with closure table if needed.
- **Cross-board hierarchy leaks** → a child on a board the viewer can't access must not expose parent/child data across the authorization boundary; enforce per-issue visibility when expanding trees.
- **Guest spam** (inherited from `auth-users-boards`) → public creation must be rate-limited/captcha-gated before production exposure.
- **Full-text search scaling** → PostgreSQL FTS is fine initially; a dedicated search index is a later option if boards grow very large.
- **Unresolved `#KEY-N` references** → must degrade gracefully (raw text), not render dead links.

## Migration Plan

Greenfield tables `issues`, `issue_tags`; add `parent_id`, `custom_sort_order` columns and indexes (`parent_id`, `ticket_key`, `assignee_id`, tag columns). No rollback concerns.

## Resolved Questions

- **Pagination**: Keyset/cursor-based, not offset — stable and fast at deep pages on large boards.
- **Issue-link back-index**: Deferred for the MVP. `#KEY-N` references are derived from text at render time; no stored link index / "linked from" query until actually requested.
