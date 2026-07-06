## ADDED Requirements

### Requirement: Board action configuration

The system SHALL allow board administrators to configure actions for a board. Each action has a type (e.g. webhook, email), type-specific configuration (e.g. target URL, recipients), and the set of roles permitted to trigger it.

#### Scenario: Admin configures a webhook action

- **WHEN** a board admin creates an action of type webhook with a target URL and permits it for ADMIN and MODERATOR
- **THEN** the system stores the action and offers it on that board's issues to those roles

#### Scenario: Non-admin cannot configure actions

- **WHEN** a non-admin attempts to create or edit a board action
- **THEN** the system rejects the request

### Requirement: Manual triggering only

The system SHALL execute actions only when triggered manually by a user from an issue. The MVP MUST NOT trigger actions automatically from status changes or other events.

#### Scenario: User triggers an action

- **WHEN** a permitted user triggers a configured action on an issue
- **THEN** the system executes the action (webhook POST or email send) for that issue

#### Scenario: No automatic execution

- **WHEN** an issue's status or fields change
- **THEN** the system does not execute any action automatically

### Requirement: Role-gated triggering

The system SHALL permit triggering an action only by users whose board role is in the action's permitted-roles set.

#### Scenario: Permitted role triggers

- **WHEN** a user whose role is permitted for an action triggers it
- **THEN** the system executes the action

#### Scenario: Non-permitted role denied

- **WHEN** a user whose role is not permitted for an action attempts to trigger it
- **THEN** the system denies the trigger and does not execute the action

### Requirement: Action execution and event emission

The system SHALL execute webhook actions as an outbound HTTP POST and email actions via the configured email transport, and MUST emit an `ACTION_TRIGGERED` event for the issue's activity log. Webhook payloads SHALL be rendered from a per-action template that supports issue-field placeholders.

#### Scenario: Webhook executed with templated payload

- **WHEN** a webhook action with a configured payload template is triggered on an issue
- **THEN** the system renders the template with that issue's field values, sends it as an HTTP POST to the configured target, and records the outcome

#### Scenario: Template placeholders resolved

- **WHEN** a webhook payload template references issue fields (e.g. ticket key, title, status)
- **THEN** the system substitutes the triggering issue's values before sending

#### Scenario: Activity records the trigger

- **WHEN** any action is triggered
- **THEN** the system emits an `ACTION_TRIGGERED` event so the issue's activity tracker logs it
