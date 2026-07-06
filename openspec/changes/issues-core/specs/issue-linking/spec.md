## ADDED Requirements

### Requirement: In-text issue references

The system SHALL detect issue references of the form `#<KEY_PREFIX>-<N>` (e.g. `#PROJ-12`) within issue descriptions and comment text and render them as links to the referenced issue.

#### Scenario: Reference rendered as link

- **WHEN** a description or comment contains `#PROJ-12` and issue `PROJ-12` exists
- **THEN** the system renders it as a link that opens `PROJ-12`

#### Scenario: Reference to a non-existent issue

- **WHEN** text contains `#PROJ-999` and no such issue exists
- **THEN** the system renders the raw text without a broken link (or clearly marks it as unresolved)

#### Scenario: Pattern boundaries

- **WHEN** text contains a token that does not match the `#[A-Z]+-[0-9]+` pattern
- **THEN** the system does not treat it as an issue reference
