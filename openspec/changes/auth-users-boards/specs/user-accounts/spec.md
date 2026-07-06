## ADDED Requirements

### Requirement: Instance super-administrator

The system SHALL support an instance-level super-administrator role that is distinct from and superior to per-board roles. A super-administrator MAY create boards and manage the global type/status catalogs. The super-administrator MUST be designatable by the operator (e.g. via configuration).

#### Scenario: Super-admin designated by configuration

- **WHEN** the operator designates a user as instance super-administrator via configuration
- **THEN** that user gains instance-level capabilities (board creation, global catalog management) regardless of any per-board role

#### Scenario: Super-admin is independent of board roles

- **WHEN** an instance super-administrator holds no membership on a given board
- **THEN** their instance-level capabilities still apply, while ordinary board-scoped actions remain governed by the per-board role model

### Requirement: OAuth-based authentication

The system SHALL authenticate registered users exclusively through a generic OpenID Connect (OIDC) provider configuration. The system SHALL NOT store user passwords. At least one OIDC provider MUST be configurable by the operator. The MVP does not ship provider-specific presets; any standards-compliant OIDC provider is configured generically.

#### Scenario: Successful OAuth login for a new user

- **WHEN** a person completes an OAuth flow with a configured provider and no account exists for their email
- **THEN** the system creates a `REGISTERED` user record with their email, display name, and OAuth provider identity, and establishes an authenticated session

#### Scenario: Returning user logs in

- **WHEN** a person completes an OAuth flow and a `REGISTERED` account already exists for their OAuth provider identity
- **THEN** the system establishes an authenticated session for that existing account without creating a duplicate

#### Scenario: No OAuth provider configured

- **WHEN** the system starts with no OAuth provider configured
- **THEN** login is unavailable and the operator is warned in startup logs

### Requirement: Shadow users for login-free submissions

The system SHALL support persistent shadow users so that login-free issue submissions retain relational integrity. A shadow user MUST have `user_kind = SHADOW`, an email, and a display name, and MUST NOT be able to log in until claimed.

#### Scenario: Shadow user created on first guest submission

- **WHEN** a guest submits content on a board that allows public creation, providing a name and email for which no user exists
- **THEN** the system creates a user with `user_kind = SHADOW` referencing that email and name, and links the submission's creator to it

#### Scenario: Existing shadow user reused

- **WHEN** a guest submits content with an email that already matches an existing user (shadow or registered)
- **THEN** the system reuses that existing user as the creator instead of creating a duplicate

#### Scenario: Shadow user cannot authenticate

- **WHEN** an unclaimed shadow user's email is presented outside a completed OAuth flow
- **THEN** the system does not grant an authenticated session

### Requirement: Claim shadow account by email

The system SHALL upgrade an existing shadow user to a registered user in place when a person completes an OAuth flow whose verified email matches the shadow account, preserving the account's identifier so all existing references transfer automatically.

#### Scenario: Guest later logs in with matching email

- **WHEN** a person completes an OAuth flow with a verified email that matches an existing `SHADOW` user
- **THEN** the system sets that user's `user_kind` to `REGISTERED`, attaches the OAuth provider identity, and keeps the same user id so all previously created issues and comments remain attributed to them

#### Scenario: Matched email is already registered

- **WHEN** a person completes an OAuth flow whose email matches an existing `REGISTERED` user
- **THEN** the system logs them into that existing account without creating a new record

### Requirement: GDPR anonymization of users

The system SHALL allow administrators to anonymize a user rather than hard-delete them, preserving referential integrity of their authored issues and comments. Anonymization MUST remove personal data (display name and email) and mark the account inactive.

#### Scenario: Admin anonymizes a registered user

- **WHEN** an administrator anonymizes a registered user
- **THEN** the system replaces the display name with a non-identifying placeholder, removes or irreversibly hashes the email, sets `is_active = false`, and leaves the user's issues and comments intact and readable

#### Scenario: Admin anonymizes a shadow user (guest erasure request)

- **WHEN** an administrator anonymizes a shadow user in response to an erasure request
- **THEN** the system removes the shadow user's name and email permanently while keeping their submitted issues and comments readable to the team

#### Scenario: Non-admin cannot anonymize

- **WHEN** a non-administrator attempts to anonymize any user
- **THEN** the system rejects the request

### Requirement: Distinct account kind and active flag

The system SHALL track `user_kind` (`SHADOW` or `REGISTERED`) independently from `is_active` (anonymization/deletion flag), so unclaimed guests and anonymized accounts are distinguishable.

#### Scenario: Distinguishing account states

- **WHEN** the system queries for unclaimed shadow accounts versus anonymized accounts
- **THEN** unclaimed guests are identified by `user_kind = SHADOW` and `is_active = true`, while anonymized accounts are identified by `is_active = false`, and the two sets do not overlap by definition
