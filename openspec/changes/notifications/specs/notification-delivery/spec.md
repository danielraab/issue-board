## ADDED Requirements

### Requirement: Event-driven dispatch

The system SHALL dispatch notifications in response to domain events (issue assigned, user mentioned, watched issue updated, comment added on a watched issue). Dispatch to external channels MUST be asynchronous so user-facing operations are not delayed.

#### Scenario: Event fans out to recipients

- **WHEN** a notification-worthy event occurs
- **THEN** the system resolves recipients and processes each recipient's enabled channels asynchronously

### Requirement: In-app notification always recorded

The system SHALL always write an in-app notification record for each recipient of a notification event, independent of external-channel preferences.

#### Scenario: In-app written regardless of external prefs

- **WHEN** a recipient has all external channels disabled for an event
- **THEN** the system still records an in-app notification for that event

### Requirement: Pluggable notification channels

The system SHALL send external notifications through a `NotificationChannel` abstraction identified by a channel type. New channel types MUST be addable without modifying core dispatch logic. The MVP SHALL implement email and PWA push.

#### Scenario: Channel discovered by type

- **WHEN** a channel implementation is registered with its channel type
- **THEN** the dispatch logic can route to it by type without code changes to the core

#### Scenario: Email and PWA delivered

- **WHEN** a recipient has email and PWA enabled for an event
- **THEN** the system sends via both the email and PWA channel implementations

#### Scenario: Adding a future channel

- **WHEN** a new channel implementation (e.g. MS Teams) is added and registered
- **THEN** it becomes available for dispatch without changes to the core notification service
