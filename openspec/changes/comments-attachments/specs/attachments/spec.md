## ADDED Requirements

### Requirement: Issue file attachments

The system SHALL allow users to attach files to an issue. Each attachment MUST record file name, abstract storage path, uploader, and be linked to its issue.

#### Scenario: Attach a file

- **WHEN** a user uploads a file to an issue
- **THEN** the system stores the file via the storage provider and records an attachment with its name, storage path, and uploader

#### Scenario: Delete an attachment removes stored file

- **WHEN** an attachment is deleted
- **THEN** the system removes both the attachment record and the underlying stored file via the storage provider

### Requirement: Inline image upload via drag-and-drop and paste

The system SHALL allow images to be inserted into issue descriptions and comments by drag-and-drop or clipboard paste. The image MUST be uploaded in the background and embedded by URL in the Markdown content.

#### Scenario: Paste an image into a comment

- **WHEN** a user pastes an image into the comment editor
- **THEN** the system uploads it, returns a URL, and embeds it as an image reference in the comment text

#### Scenario: Drag-and-drop an image into a description

- **WHEN** a user drops an image file into the description editor
- **THEN** the system uploads it and inserts an inline image reference at the drop position
