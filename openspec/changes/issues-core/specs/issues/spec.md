## ADDED Requirements

### Requirement: Issue entity

The system SHALL represent an issue with: a unique ticket key, board, title, Markdown description, type, status, priority (`LOW`/`MEDIUM`/`HIGH`/`CRITICAL`), creator/reporter, optional assignee, optional numeric estimate value, optional `custom_sort_order`, and created/updated timestamps.

#### Scenario: Issue persisted with required fields

- **WHEN** an issue is created with a title, a valid type, and a resolved status
- **THEN** the system stores it with a generated ticket key and creation timestamp

### Requirement: Member issue creation

The system SHALL allow board members to create issues. The issue type MUST be explicitly chosen (no default type). The initial status MUST be resolved by the workflow rule (lowest `sort_order` status legal for the chosen type).

#### Scenario: Member creates an issue

- **WHEN** a board member creates an issue and selects type "Bug"
- **THEN** the system assigns a ticket key, sets the creator to that member, and sets the initial status per the workflow matrix

#### Scenario: Type is mandatory

- **WHEN** a user attempts to create an issue without choosing a type
- **THEN** the system rejects the creation and requires a type

### Requirement: Guest (login-free) issue creation

The system SHALL allow login-free issue creation on boards where `allow_public_creation` is enabled. The guest MUST provide name, email, title, description, and an explicitly chosen type. The system MUST create or reuse a shadow user as the creator.

#### Scenario: Guest submits on a public board

- **WHEN** a guest submits name, email, title, description, and type on a board that allows public creation
- **THEN** the system creates or reuses a shadow user for that email, sets it as creator, and assigns the initial status per the workflow matrix

#### Scenario: Guest creation blocked when disabled

- **WHEN** a guest attempts login-free creation on a board with public creation disabled
- **THEN** the system rejects the submission

### Requirement: Inline field editing with workflow enforcement

The system SHALL allow permitted users to quickly edit issue fields (including status, assignee, priority, estimate, tags) without a full page reload. Status changes MUST be validated against the board's workflow matrix for the issue's type.

#### Scenario: Quick status change to a legal status

- **WHEN** a user changes an issue's status to one that is legal for its type per the matrix
- **THEN** the system applies the change

#### Scenario: Illegal status change rejected

- **WHEN** a user attempts to change an issue's status to one not legal for its type
- **THEN** the system rejects the change and the status is unchanged

### Requirement: Manual ranking

The system SHALL support an optional per-issue `custom_sort_order` allowing manual ranking within a list view.

#### Scenario: Sorting by manual rank

- **WHEN** issues have `custom_sort_order` values and the user sorts by manual rank
- **THEN** the system orders issues by `custom_sort_order`
