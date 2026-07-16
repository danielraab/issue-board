## Context

Builds on `auth-users-boards` (users/roles) and `issues-core` (issues/descriptions). Adds the discussion and file layers. Storage must be swappable for self-hosting: a one-command Docker deploy uses local disk; larger setups use S3/R2/MinIO. Uploads are the one area the requirements explicitly route through REST rather than the GraphQL core.

## Goals / Non-Goals

**Goals:**
- Comment threads with role-based moderation.
- @-mentions in both comments and descriptions, emitting mention events.
- Attachments + inline images via drag-and-drop and paste.
- A clean `StorageProvider` seam with local and S3 implementations.

**Non-Goals:**
- Delivering the notifications triggered by mentions/comments (owned by `notifications`) — this change only *emits* the events.
- Recording activity-log entries (owned by `activity-tracker`) — also just emits events.
- Virus scanning / content moderation of uploads (future).

## Decisions

**`StorageProvider` interface with config-based selection.** One interface: store (returns abstract path), retrieve (stream), delete, get-URL. Implementations `LocalFileSystemStorageProvider` and `S3CompatibleStorageProvider`, selected via configuration/env at startup (constructor injection). Rationale: core code stores/reads by abstract `storage_path` only; swapping backends is a config change. `attachments.storage_path` holds that abstract path, never a backend-specific URL, so re-hosting/backend changes don't invalidate records.

**Uploads via REST, not GraphQL.** File uploads (attachments, inline editor images) hit dedicated REST endpoints; the GraphQL layer handles structured data. Rationale: GraphQL multipart upload is awkward and non-standard; a thin REST endpoint is simpler and cache/stream-friendly. The editor uploads an image in the background, gets a URL back, and embeds a Markdown image reference.

**Mentions emit events; they don't deliver.** Mention detection resolves `@username` to users and emits `USER_MENTIONED`; comment creation emits `COMMENT_ADDED`. Delivery/preferences live in `notifications`; this keeps the collaboration layer decoupled from channels. Unresolvable `@tokens` render as plain text and emit nothing.

**Moderation follows the board role model.** Author can edit/delete own; MODERATOR/ADMIN can edit/delete any on their board; MEMBER cannot touch others'. Reuses `board-membership` permissions rather than inventing comment-specific ACLs.

**Attachment deletion cascades to storage.** Deleting an attachment (or its issue) must delete the underlying file through the provider to avoid orphaned blobs. Inline images pasted into text are also attachment records so they can be garbage-collected.

## Risks / Trade-offs

- **Orphaned files** (inline image referenced then removed from text) → track inline uploads as attachment records and reconcile; full GC of unreferenced blobs can be a later background job.
- **Upload abuse / large files / malicious content** → enforce size limits and MIME allowlists at the REST boundary; scanning deferred.
- **Signed-URL expiry (S3)** vs. **app-proxied download (local)** → `getUrl` semantics differ per backend; the UI must treat URLs as possibly short-lived.
- **Mention resolution across board visibility** → only suggest/resolve users the actor and target can legitimately see on that board.

## Migration Plan

Greenfield tables `comments`, `attachments`. Add storage configuration (backend selector + backend-specific settings). Default to local filesystem for the simplest self-host path. No rollback concerns.

## Resolved Questions

- **Inline-image storage**: Single `attachments` table with an `inline` boolean flag distinguishing editor-embedded images from explicit attachments (rather than a separate table). Keeps one GC path and one upload pipeline.
- **Upload limits**: Default max **10 MB**; MIME allowlist covering common images (png/jpg/gif/webp/svg) plus documents (pdf/txt/log/csv/zip); executables blocked. Operator-overridable. Enforced at the REST upload boundary.
