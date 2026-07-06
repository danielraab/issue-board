## ADDED Requirements

### Requirement: Unread badge

The system SHALL expose an unread in-app notification count for the current user for display as a bell badge.

#### Scenario: Unread count reflects new notifications

- **WHEN** a user receives new in-app notifications
- **THEN** the unread count increases accordingly

### Requirement: Notification history page

The system SHALL provide a dedicated page listing the user's in-app notifications in reverse-chronological order, each referencing its related issue and triggering activity.

#### Scenario: View notification history

- **WHEN** a user opens the notifications page
- **THEN** the system lists their in-app notifications newest first, each linking to the related issue

### Requirement: Mark as read

The system SHALL allow users to mark notifications as read, individually and in bulk, which decrements the unread count.

#### Scenario: Mark one as read

- **WHEN** a user marks a notification as read
- **THEN** it is flagged read and the unread count decreases

#### Scenario: Mark all as read

- **WHEN** a user marks all notifications as read
- **THEN** all are flagged read and the unread count becomes zero
