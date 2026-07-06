## Why

Collaboration is a core feature: issues need a discussion thread and the ability to attach files and inline images. Both comments and descriptions must support @-mentions and pasted/dropped images. Because the tool is self-hostable, file storage must be abstracted so operators can choose local disk or S3-compatible object storage without touching core logic.

## What Changes

- Add **comments**: a 1:n thread on each issue with author and timestamp, Markdown text, moderation (edit/delete) per the role model.
- Add **@-mentions**: users can be mentioned in comments and issue descriptions; mentions are detected and resolved to users (and emit mention events consumed by `notifications`).
- Add **attachments**: files can be attached to issues; images can be inserted into descriptions and comments via drag-and-drop or clipboard paste, uploaded in the background and embedded by URL.
- Add a **storage abstraction** (`StorageProvider`): a single interface with `LocalFileSystem` and `S3Compatible` implementations, selected by configuration. Core logic references abstract storage paths only.

## Capabilities

### New Capabilities
- `comments`: issue comment threads, authoring, moderation, and @-mention detection within comments and descriptions.
- `attachments`: file attachments and inline image upload (drag-and-drop / paste) with metadata records.
- `file-storage`: the pluggable storage-provider abstraction and its local/S3 implementations.

### Modified Capabilities
<!-- None. Descriptions gain mention/inline-image behavior but the issue entity itself is defined in issues-core; this change adds cross-cutting comment/attachment behavior rather than modifying an existing spec. -->

## Impact

- Depends on `auth-users-boards` (users, roles) and `issues-core` (issues, descriptions).
- New tables: `comments`, `attachments`.
- New infrastructure interface `StorageProvider` with two implementations; new REST endpoints for upload/download (uploads are handled via REST rather than GraphQL).
- Emits `USER_MENTIONED` and `COMMENT_ADDED` events later consumed by `notifications` and `activity-tracker`.
