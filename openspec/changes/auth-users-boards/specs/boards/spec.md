## ADDED Requirements

### Requirement: Board creation

The system SHALL allow instance super-administrators to create boards. Each board MUST have a name and a unique `key_prefix` used to generate ticket keys. The creating user MUST be recorded as an `ADMIN` member of the new board.

#### Scenario: Super-admin creates a board

- **WHEN** an instance super-administrator creates a board with a name and a key prefix (e.g. `PROJ`)
- **THEN** the system persists the board and records the creating user as an `ADMIN` member of it

#### Scenario: Non-super-admin cannot create a board

- **WHEN** a user who is not an instance super-administrator attempts to create a board
- **THEN** the system rejects the request

#### Scenario: Duplicate key prefix rejected

- **WHEN** a board is created with a key prefix already in use by another board
- **THEN** the system rejects the request and reports the conflict

### Requirement: Ticket-key sequencing

Each board SHALL maintain a monotonic sequence counter that produces unique, sequential ticket keys of the form `<KEY_PREFIX>-<N>` for issues created in that board.

#### Scenario: Sequential keys per board

- **WHEN** issues are created in a board with prefix `PROJ`
- **THEN** they receive keys `PROJ-1`, `PROJ-2`, `PROJ-3`, … with no gaps introduced by the counter and no reuse of a number

#### Scenario: Concurrent creation stays unique

- **WHEN** two issues are created concurrently in the same board
- **THEN** each receives a distinct ticket key and the counter reflects both

### Requirement: Public-creation toggle

Each board SHALL have an `allow_public_creation` flag that controls whether login-free (guest) issue creation is permitted for that board. It MUST default to disabled.

#### Scenario: Public creation enabled

- **WHEN** a board has `allow_public_creation = true`
- **THEN** the system exposes a login-free creation entry point for that board

#### Scenario: Public creation disabled

- **WHEN** a board has `allow_public_creation = false` and a guest attempts login-free creation
- **THEN** the system rejects the attempt
