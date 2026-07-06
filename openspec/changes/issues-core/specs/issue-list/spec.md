## ADDED Requirements

### Requirement: Full-text search

The system SHALL provide free-text search over issue title and description within a board.

#### Scenario: Search by keyword

- **WHEN** a user searches for a term present in an issue's title or description
- **THEN** the system returns matching issues

### Requirement: Quick filters

The system SHALL provide quick filters for the list view including: open/closed by status `state` metatype, assigned-to-me, status, type, priority, and tag. Filters MUST be combinable.

#### Scenario: Filter open issues assigned to me

- **WHEN** a user applies "open" and "assigned to me"
- **THEN** the system returns only issues whose status `state` is `OPEN` and whose assignee is the current user

#### Scenario: Combine filters

- **WHEN** a user applies status, type, and tag filters together
- **THEN** the system returns issues matching all applied filters

### Requirement: Sorting

The system SHALL allow sorting the list by creation date, update date, and manual `custom_sort_order`.

#### Scenario: Sort by most recently updated

- **WHEN** a user sorts by update date descending
- **THEN** the system returns issues ordered by `updated_at` descending

### Requirement: Pagination / lazy loading

The system SHALL page issue results and MUST NOT load an entire board's issues at once.

#### Scenario: Paged results

- **WHEN** a board contains more issues than one page
- **THEN** the system returns a bounded page and a means to fetch subsequent pages (offset/cursor or infinite scroll)

### Requirement: Cross-board dashboard aggregations

The system SHALL provide a dashboard that shows the boards a user can access plus board-spanning lists of issues "assigned to me" and issues the user is "watching", scoped to open issues by the status `state` metatype.

#### Scenario: Assigned-to-me across boards

- **WHEN** a user opens the dashboard
- **THEN** the system returns their open assigned issues aggregated across all boards they can access

#### Scenario: Watching across boards

- **WHEN** a user opens the dashboard
- **THEN** the system returns the open issues the user is watching aggregated across boards (watch membership provided by the notifications capability)
