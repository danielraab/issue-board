## ADDED Requirements

### Requirement: Watch and unwatch issues

The system SHALL allow users to watch and unwatch an issue. Watch membership MUST be queryable per issue and per user.

#### Scenario: Watch an issue

- **WHEN** a user watches an issue
- **THEN** the system records the user as a watcher of that issue

#### Scenario: Unwatch an issue

- **WHEN** a watching user unwatches an issue
- **THEN** the system removes them from that issue's watchers

### Requirement: Recipient resolution for issue events

The system SHALL resolve the set of users to notify for a given issue event, including the new assignee (for assignment), the mentioned user (for mentions), and all watchers (for updates and watched-issue comments).

#### Scenario: Watchers resolved on update

- **WHEN** a watched issue is updated
- **THEN** the system includes all its watchers in the recipient set for that event

#### Scenario: Assignee resolved on assignment

- **WHEN** an issue is assigned to a user
- **THEN** the system includes that assignee in the recipient set for the assignment event
