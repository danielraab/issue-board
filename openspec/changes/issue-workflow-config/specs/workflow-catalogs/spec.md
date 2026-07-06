## ADDED Requirements

### Requirement: Global issue-type catalog

The system SHALL maintain a global, system-wide catalog of issue types. Only instance super-administrators MAY add, edit, or remove global types. Each type has a name and an `is_board_default` flag.

#### Scenario: Super-admin adds a global type

- **WHEN** an instance super-administrator adds a global issue type named "Bug"
- **THEN** it becomes available for any board to activate

#### Scenario: Non-super-admin cannot edit the catalog

- **WHEN** a user who is not an instance super-administrator attempts to add or edit a global issue type
- **THEN** the system rejects the request

### Requirement: Global issue-status catalog with state metatype

The system SHALL maintain a global, system-wide catalog of issue statuses. Each status has a name, an `is_board_default` flag, and a `state` metatype of `OPEN` or `CLOSED`. Only instance super-administrators MAY manage global statuses.

#### Scenario: Super-admin adds a closed-state status

- **WHEN** an instance super-administrator adds a global status "Done" with `state = CLOSED`
- **THEN** it becomes available for boards to activate, and issues in that status are treated as closed

#### Scenario: Open/closed filtering by metatype

- **WHEN** the system filters issues by open vs. closed
- **THEN** it uses the status `state` metatype rather than matching individual status names

### Requirement: Board-default flags

The system SHALL use the `is_board_default` flag on global types and statuses as the template copied into newly created boards.

#### Scenario: Defaults marked for bootstrap

- **WHEN** an administrator marks a set of global types and statuses as `is_board_default = true`
- **THEN** those entries are the ones copied into each newly created board's configuration
