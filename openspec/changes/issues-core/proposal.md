## Why

Issues are the core object of the tool. With identity (`auth-users-boards`) and configuration (`issue-workflow-config`) in place, this change delivers the actual tickets: creating and editing them (including login-free guest creation), the list view that replaces a Kanban board, free-form tags with search, parent/child hierarchy, and in-text issue linking. Because the MVP is list-first, an efficient, filterable, paginated list with quick inline editing is the primary workspace.

## What Changes

- Add the **issue** entity: ticket key, title, description (Markdown), type, status, priority, creator/reporter, assignee, numeric estimate value, timestamps, and a nullable `custom_sort_order` for manual ranking.
- Add **issue creation** for members, honoring the initial-status rule from `issue-workflow-config`; and **guest (login-free) creation** on boards where enabled, creating/reusing a shadow user as creator.
- Add **inline/quick editing** of fields (status, assignee, priority, etc.) with transition legality enforced by the workflow matrix.
- Add **free-form tags**: arbitrary tags per issue with explicit order, searchable/filterable in the list and dashboard.
- Add the **list view**: full-text search over title/description, quick filters (open/closed metatype, assigned-to-me, status, type, priority, tag), sorting (created/updated/custom order), and pagination / lazy loading.
- Add a **cross-board dashboard**: boards the user can access, plus board-spanning "assigned to me" and "watching" lists (watch data provided later by `notifications`).
- Add **parent/child hierarchy**: a nullable `parent_id` self-reference with **unlimited depth** and **cross-board linking allowed**, guarded by full-tree cycle detection.
- Add **in-text issue linking**: `#PROJ-12` references in descriptions/comments render as links to the target issue.

## Capabilities

### New Capabilities
- `issues`: the issue entity, creation (member + guest), inline editing, and field validation against the workflow.
- `issue-tags`: free-form, ordered tags and tag-based search/filter.
- `issue-hierarchy`: parent/child links with unlimited depth, cross-board support, and cycle prevention.
- `issue-list`: list-view search, filtering, sorting, pagination, and the cross-board dashboard aggregations.
- `issue-linking`: `#KEY-N` reference detection and rendering in rich text.

### Modified Capabilities
<!-- None. -->

## Impact

- Depends on `auth-users-boards` (users, boards, roles, shadow users, ticket sequencing) and `issue-workflow-config` (types, statuses, matrix, estimation unit).
- New tables: `issues`, `issue_tags`. Adds `parent_id`, `custom_sort_order` to `issues`.
- Provides the issue object that `comments-attachments`, `activity-tracker`, `notifications`, and `actions-audit` all attach to.
- Ticket keys generated via the per-board sequence from `auth-users-boards`.
