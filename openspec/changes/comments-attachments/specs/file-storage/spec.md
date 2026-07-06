## ADDED Requirements

### Requirement: Pluggable storage provider

The system SHALL access all file storage through a single `StorageProvider` abstraction that supports storing, retrieving, deleting, and producing a URL for a file by abstract storage path. Core logic MUST NOT depend on the concrete storage backend.

#### Scenario: Store and retrieve via abstraction

- **WHEN** core logic stores a file
- **THEN** it receives an abstract storage path and can later retrieve, delete, or obtain a URL for the file using only that path

#### Scenario: Backend selected by configuration

- **WHEN** the operator configures the storage backend
- **THEN** the system loads the matching provider implementation without changes to core logic

### Requirement: Local filesystem and S3-compatible implementations

The system SHALL provide at least a local-filesystem implementation and an S3-compatible implementation (usable with AWS S3, Cloudflare R2, MinIO) of the storage provider.

#### Scenario: Local filesystem storage

- **WHEN** the local provider is configured with a directory
- **THEN** files are stored under that directory and served/downloaded through the application

#### Scenario: S3-compatible storage

- **WHEN** the S3-compatible provider is configured with credentials and a bucket
- **THEN** files are stored in the bucket and URLs (public or signed) are produced for retrieval
