## ADDED Requirements

### Requirement: Per-issue activity log

The system SHALL maintain an append-only, chronological activity log for each issue, visible to users who can access the issue.

#### Scenario: Activity shown on issue

- **WHEN** a user opens an issue
- **THEN** the system returns its activity entries in chronological order

#### Scenario: Log is append-only

- **WHEN** an activity entry has been recorded
- **THEN** the system does not allow editing or deleting that entry through normal operations

### Requirement: Recorded event types

The system SHALL record activity entries for at least: issue creation, field changes (with old and new value), attachment added/removed, comment added, and manual action triggered.

#### Scenario: Field change records old and new value

- **WHEN** an issue's status changes from "Backlog" to "In Progress"
- **THEN** the system records an entry capturing the field, old value "Backlog", and new value "In Progress"

#### Scenario: Action trigger references the audit log

- **WHEN** a user triggers a manual action on an issue
- **THEN** the system records an activity entry referencing the corresponding action audit record

### Requirement: Entry metadata

Each activity entry SHALL record the actor (including a shadow user for guest changes), a timestamp with timezone, an activity type, and a payload describing the change detail.

#### Scenario: Guest change attributed to shadow user

- **WHEN** a guest (shadow user) changes an issue via an allowed path
- **THEN** the recorded entry attributes the change to that shadow user with a timezone-aware timestamp

### Requirement: Asynchronous event-driven population

The system SHALL populate the activity log asynchronously in response to domain events, so recording does not delay the user-facing operation.

#### Scenario: Edit is not blocked by logging

- **WHEN** a user edits an issue
- **THEN** the edit completes without waiting for the activity entry to be written, and the entry is recorded shortly after via the event consumer
