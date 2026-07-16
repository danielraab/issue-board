## 1. Storage abstraction

- [ ] 1.1 Define `StorageProvider` interface (store→path, retrieve stream, delete, getUrl)
- [ ] 1.2 Implement `LocalFileSystemStorageProvider` (configurable directory)
- [ ] 1.3 Implement `S3CompatibleStorageProvider` (S3/R2/MinIO; public or signed URLs)
- [ ] 1.4 Wire configuration/env-based provider selection (constructor injection; choose implementation at startup based on config)

## 2. Data model

- [ ] 2.1 Create `comments` table (id, issue_id FK, author_id FK, text, created_at, updated_at)
- [ ] 2.2 Create `attachments` table (id, issue_id FK, file_name, storage_path, uploaded_by FK, inline flag)

## 3. Comments

- [ ] 3.1 Add/list comments (chronological), access-scoped to issue viewers
- [ ] 3.2 Edit/delete with role rules (author, MODERATOR/ADMIN any, MEMBER own only)
- [ ] 3.3 Emit `COMMENT_ADDED` event on new comment

## 4. Mentions

- [ ] 4.1 Detect and resolve `@username` in comments and descriptions
- [ ] 4.2 Mention suggestion menu (board-visible users)
- [ ] 4.3 Emit `USER_MENTIONED` per resolved mention; render unresolved as plain text

## 5. Attachments & inline images

- [ ] 5.1 REST upload endpoint → store via provider, create attachment record
- [ ] 5.2 REST download/serve endpoint (local proxy / S3 URL)
- [ ] 5.3 Editor drag-and-drop + clipboard paste → background upload → embed Markdown image URL
- [ ] 5.4 Delete attachment → remove record and underlying file via provider
- [ ] 5.5 Enforce upload limits at the REST boundary: default 10 MB max, MIME allowlist (images png/jpg/gif/webp/svg + docs pdf/txt/log/csv/zip), block executables; operator-overridable

## 6. Verification

- [ ] 6.1 Tests: comment CRUD + moderation role matrix
- [ ] 6.2 Tests: mention detection/resolution + event emission; unresolved mentions
- [ ] 6.3 Tests: upload/download round-trip for both providers; delete cascades to storage
