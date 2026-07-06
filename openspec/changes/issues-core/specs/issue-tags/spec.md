## ADDED Requirements

### Requirement: Free-form ordered tags

The system SHALL allow issues to be marked with arbitrary, free-form tags created on the fly. Each tag on an issue MUST have an explicit `sort_order` so tags render in the creator's intended order.

#### Scenario: Tag created by typing

- **WHEN** a user types a new tag that does not yet exist and adds it to an issue
- **THEN** the system attaches the tag to the issue with the next `sort_order`

#### Scenario: Tags render in order

- **WHEN** an issue with multiple tags is displayed
- **THEN** the tags appear ordered by their `sort_order`

### Requirement: Tag-based search and filtering

The system SHALL allow filtering and searching issues by tag in the board list view and on the dashboard.

#### Scenario: Filter list by tag

- **WHEN** a user filters the list by tag "frontend"
- **THEN** the system returns only issues carrying that tag

#### Scenario: Tag suggestions from existing tags

- **WHEN** a user begins typing a tag in a filter or on an issue
- **THEN** the system suggests previously used tags matching the input
