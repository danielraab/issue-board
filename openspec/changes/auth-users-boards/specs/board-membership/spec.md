## ADDED Requirements

### Requirement: Per-board role assignment

The system SHALL assign each member of a board exactly one role from `ADMIN`, `MODERATOR`, `MEMBER`, scoped to that board. A user MAY hold different roles on different boards.

#### Scenario: User has different roles across boards

- **WHEN** a user is an `ADMIN` on board A and a `MEMBER` on board B
- **THEN** the system enforces admin permissions on board A and member permissions on board B independently

#### Scenario: Single role per board

- **WHEN** a user is added to a board
- **THEN** the system stores exactly one role for that (board, user) pair

### Requirement: Role-based board permissions

The system SHALL grant capabilities by role: `ADMIN` has full access including board settings, role management, and destructive/anonymization operations; `MODERATOR` can manage and edit issues and moderate comments but cannot access board settings; `MEMBER` can create, edit, and comment on issues but cannot moderate others' content or change settings.

#### Scenario: Member cannot open board settings

- **WHEN** a `MEMBER` attempts to access board configuration
- **THEN** the system denies access

#### Scenario: Moderator can moderate comments but not settings

- **WHEN** a `MODERATOR` edits or deletes another user's comment
- **THEN** the system permits it, but denies any attempt by that moderator to change board settings

#### Scenario: Admin manages membership

- **WHEN** an `ADMIN` adds, removes, or changes the role of a board member
- **THEN** the system applies the change

### Requirement: Board visibility scoped to membership

The system SHALL only expose a board and its issues to users who are members of that board (or via an explicitly allowed public entry point).

#### Scenario: Non-member cannot see board

- **WHEN** a user who is not a member of a board requests its issues through an authenticated view
- **THEN** the system does not return that board's data
