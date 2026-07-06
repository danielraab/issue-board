## ADDED Requirements

### Requirement: Per-user event/channel preference matrix

The system SHALL store, per user, whether each external channel is enabled for each notification event type. Dispatch to an external channel MUST occur only when the recipient has enabled that channel for that event.

#### Scenario: Channel disabled for an event suppresses external send

- **WHEN** a user has PWA disabled for the "mentioned" event and email enabled
- **THEN** a mention notifies them by email but not PWA

#### Scenario: Default preferences

- **WHEN** a user has not customized preferences
- **THEN** the system applies sensible defaults for external channels

### Requirement: In-app channel is always on

The system SHALL treat the in-app channel as always enabled and MUST NOT allow a user to disable in-app notifications.

#### Scenario: In-app cannot be turned off

- **WHEN** a user edits their notification preferences
- **THEN** the in-app channel is presented as always-on and cannot be disabled, while external channels are individually toggleable per event

### Requirement: Preference editing

The system SHALL let users edit their notification preferences as an event×channel matrix on their profile/settings.

#### Scenario: User toggles a channel for an event

- **WHEN** a user enables email for the "watched issue updated" event
- **THEN** subsequent such events notify them by email
