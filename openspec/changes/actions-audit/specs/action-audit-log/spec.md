## ADDED Requirements

### Requirement: Append-only action execution log

The system SHALL record every action execution in an append-only audit log capturing the board, issue, triggering user, action type, outcome (`SUCCESS`/`FAILED`), timestamp, and failure detail when applicable.

#### Scenario: Successful execution logged

- **WHEN** an action executes successfully
- **THEN** the system records an audit entry with the actor, action type, issue, `SUCCESS`, and timestamp

#### Scenario: Failed execution logged with detail

- **WHEN** a webhook action fails (e.g. non-2xx response or timeout)
- **THEN** the system records an audit entry with `FAILED` and the response/error detail

#### Scenario: Log is append-only

- **WHEN** an audit entry exists
- **THEN** the system does not allow editing or deleting it through normal operations

### Requirement: Audit log visibility

The system SHALL allow board administrators to view the action audit log for their board.

#### Scenario: Admin reviews action history

- **WHEN** a board admin opens the action audit log
- **THEN** the system lists executions for that board with actor, action, issue, outcome, and time
