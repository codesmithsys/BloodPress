# BloodPress Media Library Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deliver authenticated multipart media uploads, attachment management, safe media serving, and REST media endpoints.

**Architecture:** Add a multipart parser that consumes the HTTP library's raw body, enforces total and per-file limits before allocating/saving, and returns one validated file. Store bytes under the configured uploads root using a generated name; represent attachments using `bp_posts` and `bp_postmeta`. Admin and REST handlers share the same service functions. File serving resolves a registered attachment and verifies the final path stays beneath the uploads root.

**Tech Stack:** Blood 0.0.29, `http` 0.0.29, SQLite through `sql`/`sql.sqlite`, `std.sys.Fs` bounded reads and atomic writes, existing `bp_posts` / `bp_postmeta`, HTTP raw-body routes.

## Global Constraints

- Store uploads under `bp-content/uploads/YYYY/MM/` beneath the configured BloodPress content root.
- Accept one file per request with a 10 MiB file limit and a 1 MiB multipart-overhead allowance.
- Allow JPEG, PNG, GIF, WebP, AVIF, PDF, MP3, WAV, OGG audio, MP4, and WebM video only; require an allowed extension and matching declared/sniffed type.
- Reject HTML, SVG, executables, scripts, and archives.
- Admin routes require a valid BloodPress session and one-time CSRF nonces. Generate 24 random bytes per nonce, store only the token digest with user/action/expiry in SQLite, expire after two hours, and consume on successful verification.
- Never derive storage paths directly from untrusted filenames; serve only registered attachment paths beneath the uploads root.
- On upload failure, leave no partial file or attachment record; preserve existing BloodPress database contents and files.

---

### Task 1: Add one-time state-change nonces

**Files:**
- Modify: `db.blood`
- Modify: `nonce.blood`
- Test: inline Blood tests in `nonce.blood`

**Interfaces:**
- Produces `bloodpress.nonce.issue(user_id: i64, action: str) -> str needs { sql.Db, std.sys.Random, std.sys.Clock } fails { sql.Error, std.os.Errno }`.
- Produces `bloodpress.nonce.consume(token: str, user_id: i64, action: str) -> bool needs { sql.Db, std.sys.Clock } fails { sql.Error }`.
- Add `bp_nonces(id, token_digest, user_id, action, expires_at)` and indexes on token digest and expiry.

- [ ] **Step 1: Write failing nonce tests**

Add tests proving a correct token validates once, cannot be replayed, cannot be used for a different user/action, and expires after its deadline using a deterministic clock/random provider where available.

```blood
assert consume(token, user_id, "media.upload")?
assert !consume(token, user_id, "media.upload")?
assert !consume(other_token, user_id + 1, "media.upload")?
```

- [ ] **Step 2: Run `blood test` and confirm the new nonce cases fail**

Run: `blood test --engine native`  
Expected: new nonce tests fail because issue/consume and nonce storage are not implemented.

- [ ] **Step 3: Implement the nonce table and issue/consume functions**

Hash the random token before persistence using the existing crypto service, compare digest plus user/action/expiry, and delete a valid nonce in the same database operation path so replay fails. Keep errors propagated rather than treating database errors as an invalid token.

- [ ] **Step 4: Run `blood check` and `blood test --engine native`**

Expected: check succeeds and the nonce cases pass.

- [ ] **Step 5: Commit**

```powershell
git add db.blood nonce.blood
git commit -m "feat: add one-time CSRF nonces"
```

### Task 2: Implement bounded multipart parsing and media validation

**Files:**
- Create: `media.blood`
- Test: inline Blood tests in `media.blood`

**Interfaces:**
- `UploadFile { original_name: str, declared_type: str, detected_type: str, bytes: Vec<u8> }`.
- `parse_multipart(content_type: str, body: [u8]) -> UploadFile` rejects absent/invalid boundary, missing file part, malformed disposition, duplicate file parts, and payloads exceeding 11 MiB total or 10 MiB file bytes.
- `validate_upload(file: UploadFile) -> ValidatedUpload` checks the explicit extension/MIME/signature allowlist.

- [ ] **Step 1: Add failing parser and validator tests**

Test valid binary multipart bytes are unchanged; malformed/missing boundary; no file part; multiple file parts; over-10-MiB file; over-11-MiB body; filename `../../outside.exe`; extension/type mismatch; valid JPEG/PNG/PDF/MP3/WAV/OGG/MP4/WebM signatures; reject HTML/SVG/ZIP/PE magic.

- [ ] **Step 2: Run `blood test --engine native` and confirm failure**

Expected: media parser/validator tests fail because the module does not exist yet.

- [ ] **Step 3: Implement a bounded byte scanner**

Parse only the first permitted file part, require CRLF framing and a closing boundary, cap body and part bytes before copying, strip client path components from the original filename, and classify bytes from signatures instead of trusting the client MIME header. Do not decode the file payload as UTF-8.

- [ ] **Step 4: Run all Blood tests**

Run: `blood check; blood test --engine native`  
Expected: check and every parser/validator test pass.

- [ ] **Step 5: Commit**

```powershell
git add media.blood
git commit -m "feat: parse and validate bounded media uploads"
```

### Task 3: Persist and serve attachment files

**Files:**
- Modify: `media.blood`
- Modify: `db.blood`
- Test: inline Blood tests in `media.blood`

**Interfaces:**
- `save(user_id: i64, file: ValidatedUpload) -> Attachment` writes a unique generated filename under year/month folders using `std.path` and `std.sys.Fs.write_atomic`; inserts an attachment post and postmeta (`_bp_attached_file`, `_bp_attachment_metadata`, `_bp_attachment_mime_type`).
- `list(page: i64, per_page: i64) -> Vec<Attachment>` queries attachment posts only.
- `get(id: i64) -> Option<Attachment>` returns metadata for attachment posts only.
- `read_registered(id: i64) -> (Attachment, Vec<u8>)` resolves the registered relative path, checks normalized containment, and uses a bounded no-follow read.
- `delete(id: i64)` deletes the registered file first safely, then attachment metadata and row; no caller-supplied path is accepted.

- [ ] **Step 1: Add failing persistence tests**

Use a temporary upload root and a test filesystem layer. Verify create/list/get/read byte-for-byte, MIME and dimensions metadata, delete, repeated delete behavior, and refusal to read/delete a path escaping the root.

- [ ] **Step 2: Run tests and confirm persistence cases fail**

Expected: the attachment APIs are not yet implemented.

- [ ] **Step 3: Implement schema additions and file/database ordering**

Use additive idempotent migrations. Generate a random hex basename, preserve a sanitized original name in metadata, create directories, write atomically, then insert the attachment and metadata. If SQL fails after writing, remove the just-written generated file. On deletion, verify record/path containment before file removal; only then remove DB rows.

- [ ] **Step 4: Run `blood check` and all tests**

Expected: persistence tests pass and existing posts/comments/users tests remain green.

- [ ] **Step 5: Commit**

```powershell
git add media.blood db.blood
git commit -m "feat: persist and serve media attachments"
```

### Task 4: Wire admin media UI and authenticated upload routes

**Files:**
- Modify: `site.blood`
- Modify: `admin.blood`
- Modify: `media.blood`
- Test: inline Blood tests and HTTP smoke tests

**Interfaces:**
- `GET /bp-admin/upload.php`: authenticated media grid + single-file multipart form + one-time `media.upload` nonce.
- `POST /bp-admin/upload.php`: requires authenticated admin, consumes nonce, parses and saves one file; redirects with a success notice or renders a validation error.
- `GET /media/{id}`: serves only a database-registered attachment with recorded `Content-Type`, `X-Content-Type-Options: nosniff`, and safe `Content-Disposition`.
- `POST /bp-admin/upload-delete.php`: authenticated, nonce-protected delete by attachment id.

- [ ] **Step 1: Write failing route/authorization tests**

Assert unauthenticated upload is redirected/rejected, missing/invalid nonce is rejected, valid multipart upload produces an attachment, and an unknown media ID does not expose a file.

- [ ] **Step 2: Run tests to confirm route gaps**

Expected: router does not yet implement functional media upload/list/serve/delete.

- [ ] **Step 3: Implement admin list/form and route handlers**

Add routes using `@http.raw_body(body)` and the HTTP library's bounded body plan at 11 MiB. Share parser/storage code with REST endpoints. Render filenames via HTML escaping, never interpolate upload bytes or paths into markup.

- [ ] **Step 4: Verify through live HTTP**

Install a fresh site; upload a small valid image; confirm the media screen lists it and `/media/{id}` returns exact bytes and MIME. Confirm traversal, disallowed types, oversized data, wrong nonce, and unknown ID fail without creating a record/file.

- [ ] **Step 5: Commit**

```powershell
git add site.blood admin.blood media.blood
git commit -m "feat: add authenticated media library"
```

### Task 5: Add REST media collection/item endpoints and docs

**Files:**
- Modify: `site.blood`
- Modify: `rest.blood`
- Modify: `README.md`
- Test: HTTP smoke test script or inline test module

**Interfaces:**
- `GET /bp-json/bp/v2/media` lists paged attachment JSON.
- `GET /bp-json/bp/v2/media/{id}` returns one attachment or a BloodPress-shaped not-found response.
- `POST /bp-json/bp/v2/media` accepts the same bounded multipart upload and requires an authenticated session.
- `DELETE /bp-json/bp/v2/media/{id}` requires an authenticated session and one-time REST nonce/header token.

- [ ] **Step 1: Add REST route tests**

Cover anonymous read, authenticated multipart create, list visibility, item retrieval, unauthorized mutation, valid delete, and invalid id.

- [ ] **Step 2: Implement JSON representation and routes**

Use a single attachment JSON renderer for list/item/create. Return 201 on create, 200 on delete, 400 for invalid multipart/type/size, 401 for unauthenticated writes, and 404 for missing attachment IDs.

- [ ] **Step 3: Update README and verify whole app**

Document storage root, exact allowlist, 10 MiB limit, endpoints, and backup considerations. Run `blood check`, `blood test --engine native`, native build, then end-to-end install/upload/list/serve/delete/restart tests.

- [ ] **Step 4: Commit**

```powershell
git add site.blood rest.blood README.md
git commit -m "feat: expose media library through REST API"
```
