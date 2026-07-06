## ADDED Requirements

### Requirement: Parent/child issue links

The system SHALL allow an issue to reference a parent issue via a nullable `parent_id`. Hierarchy depth is unlimited, and a parent and child MAY belong to different boards.

#### Scenario: Assign a parent

- **WHEN** a user sets issue B's parent to issue A
- **THEN** the system stores the link and B appears as a child of A

#### Scenario: Cross-board parent allowed

- **WHEN** a user sets a parent that lives on a different board than the child
- **THEN** the system permits the link

#### Scenario: Multi-level nesting allowed

- **WHEN** issue C's parent is B and B's parent is A
- **THEN** the system permits the chain A → B → C (no depth limit)

### Requirement: Cycle prevention

The system SHALL reject any parent assignment that would create a cycle, including direct self-reference and indirect cycles across the full ancestry chain.

#### Scenario: Self-reference rejected

- **WHEN** a user sets an issue's parent to itself
- **THEN** the system rejects the assignment

#### Scenario: Indirect cycle rejected

- **WHEN** A → B → C exists and a user attempts to set A's parent to C
- **THEN** the system detects the cycle across the ancestry chain and rejects the assignment

### Requirement: Child listing and navigation

The system SHALL expose an issue's children and its parent so the UI can list sub-issues on a parent and show parent context on a child.

#### Scenario: List children of a parent

- **WHEN** an issue with children is opened
- **THEN** the system returns its child issues (with their status and assignee) for display

#### Scenario: Parent context on a child

- **WHEN** a child issue is opened
- **THEN** the system returns its parent reference for breadcrumb/navigation display
