## ADDED Requirements

### Requirement: Per-board activation and ordering of catalog entries

The system SHALL let board administrators select which global issue types and statuses are active on their board and assign each an explicit `sort_order` that governs display order in the UI.

#### Scenario: Admin activates a subset with ordering

- **WHEN** a board admin activates statuses "Backlog", "In Progress", "Done" with sort orders 1, 2, 3
- **THEN** the board exposes exactly those statuses in that order

#### Scenario: Only active entries are selectable

- **WHEN** a global type or status is not activated on a board
- **THEN** it is not offered when creating or editing issues on that board

### Requirement: Board bootstrap from defaults

The system SHALL copy all global types and statuses flagged `is_board_default` into a board's configuration when the board is created, so a new board is usable without manual setup.

#### Scenario: New board pre-populated

- **WHEN** an administrator creates a new board
- **THEN** the board's active types and statuses are initialized from the current set of `is_board_default` global entries, with a default `sort_order`

### Requirement: Workflow matrix

The system SHALL maintain, per board, a workflow matrix defining which (type, status) combinations are legal. A status MAY be legal for a given type only if both are active on the board.

#### Scenario: Legal combination defined

- **WHEN** a board admin marks type "Bug" as allowed to hold status "Code Review"
- **THEN** issues of type "Bug" on that board may be set to "Code Review"

#### Scenario: Illegal transition rejected

- **WHEN** a user attempts to set an issue to a status not legal for its type per the board's matrix
- **THEN** the system rejects the change

### Requirement: Every active type must have at least one legal status

The system SHALL reject any board workflow configuration in which an active type maps to zero legal statuses, because such a type could never receive a valid initial status.

#### Scenario: Configuration leaving a type with no status is rejected

- **WHEN** a board admin saves a matrix where active type "Bug" has no legal status
- **THEN** the system rejects the save and reports which type is unsatisfied

### Requirement: Initial-status resolution (matrix wins)

The system SHALL determine a new issue's initial status as the status with the lowest `sort_order` among the statuses that are legal for the issue's chosen type per the board's workflow matrix.

#### Scenario: Initial status honors both order and matrix

- **WHEN** a new issue of type "Bug" is created and the lowest-`sort_order` board status is "Backlog" but the matrix only permits "Bug" in "Triage" (next in order) and later statuses
- **THEN** the issue's initial status is "Triage" (lowest-order status legal for "Bug"), not "Backlog"

#### Scenario: Simple case

- **WHEN** a new issue's type permits the lowest-`sort_order` board status
- **THEN** that lowest-order status is assigned as the initial status

### Requirement: Per-board estimation unit

The system SHALL store a single estimation unit per board (`STORY_POINTS`, `HOURS`, or `DAYS`) configured by admins, so that estimate values within a board are directly comparable and aggregatable. The unit MUST NOT be chosen per issue.

#### Scenario: Admin sets board estimation unit

- **WHEN** a board admin sets the estimation unit to `STORY_POINTS`
- **THEN** all issues on that board interpret their estimate value in story points

#### Scenario: Unit change applies board-wide

- **WHEN** a board admin changes the estimation unit
- **THEN** the new unit applies to the whole board's estimate values (no per-issue override exists)
