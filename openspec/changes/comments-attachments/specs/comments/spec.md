## ADDED Requirements

### Requirement: Issue comment threads

The system SHALL allow users with access to an issue to add Markdown comments. Each comment MUST record its author and creation timestamp and belong to exactly one issue.

#### Scenario: Add a comment

- **WHEN** a user with access to an issue posts a comment
- **THEN** the system stores it with the author and timestamp and displays it in the issue's thread

#### Scenario: Comments ordered chronologically

- **WHEN** an issue's comments are displayed
- **THEN** they appear in chronological order

### Requirement: Comment moderation by role

The system SHALL allow a comment's author to edit or delete their own comment, and allow `MODERATOR` and `ADMIN` roles to edit or delete any comment on their board. `MEMBER` users MUST NOT modify others' comments.

#### Scenario: Author edits own comment

- **WHEN** a user edits a comment they authored
- **THEN** the system applies the edit

#### Scenario: Moderator deletes another user's comment

- **WHEN** a moderator deletes a comment authored by someone else on their board
- **THEN** the system removes the comment

#### Scenario: Member cannot edit others' comments

- **WHEN** a member attempts to edit a comment they did not author
- **THEN** the system rejects the attempt

### Requirement: @-mentions in comments and descriptions

The system SHALL detect @-mentions of users within comment text and issue descriptions, resolve them to user accounts, and emit a mention event for each mentioned user.

#### Scenario: Mention a user in a comment

- **WHEN** a comment contains `@username` resolving to a board-visible user
- **THEN** the system records the mention and emits a `USER_MENTIONED` event for that user

#### Scenario: Mention suggestion menu

- **WHEN** a user types `@` in the editor
- **THEN** the system offers a suggestion menu of mentionable users

#### Scenario: Unresolvable mention

- **WHEN** text contains `@` followed by a token that does not resolve to a user
- **THEN** the system renders it as plain text and emits no mention event
