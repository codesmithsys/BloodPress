# BloodPress Media, Themes, and Extensions Design

**Date:** 2027-01-01  
**Status:** Approved for implementation planning  
**Scope:** Media library, BloodPress-native theme hierarchy/manager, and compiled Blood extensions/plugin manager.

## Goals

1. Make media upload, management, and serving usable through the admin UI and REST API.
2. Replace the hard-coded frontend layout with a safe BloodPress-native template hierarchy and manageable installed themes.
3. Make compiled Blood extensions discoverable and activatable/deactivatable in the admin without pretending Blood can execute arbitrary plugin code at runtime.
4. Keep uploads, templates, and extension activation bounded, validated, and testable.

## Explicit non-goals

- Execute PHP themes or plugins or promise compatibility with the BloodPress PHP ecosystem.
- Upload and dynamically execute arbitrary plugin binaries/source code.
- Accept executable, HTML, SVG, or archive media by default.
- Implement unrelated BloodPress gaps such as multisite, cron, mail, Gutenberg, or a full PHP compatibility runtime.

## 1. Media library

### Storage and data model

- Store files under `bp-content/uploads/YYYY/MM/` beneath a configured BloodPress content root.
- Generate storage names server-side; retain the original filename only as metadata. Normalize and validate all paths and never derive a path directly from an untrusted filename.
- Represent each upload as an attachment in `bp_posts` (`post_type = 'attachment'`) and store MIME type, byte size, original filename, and generated relative path in `bp_postmeta`.
- Create the required content directory at startup or at first upload, without overwriting existing user files.

### Upload and serving

- Provide an authenticated admin upload form using standard browser `multipart/form-data`; parse the HTTP raw body with a bounded parser.
- Accept one file per request with a 10 MiB file limit and a 1 MiB multipart-overhead allowance. Allow JPEG, PNG, GIF, WebP, AVIF, PDF, MP3, WAV, OGG audio, MP4, and WebM video only; require an allowed extension and matching declared/sniffed type. Reject HTML, SVG, executables, scripts, and archives.
- On failure, return a clear client error and ensure neither partial files nor attachment records remain. On success, persist file and metadata and render the media library/list.
- Serve only registered attachment paths after normalization and containment checks under the uploads root. Support correct content type and safe download headers. No arbitrary filesystem reads.
- Add authenticated REST list/single/create/delete endpoints using the same validation and storage code.
- Add admin list, upload, preview, and delete actions.

## 2. BloodPress-native themes and template hierarchy

### Theme package format

- A theme is a directory under `bp-content/themes/<slug>/` with a `bloodpress-theme.json` manifest, HTML template files, optional `style.css`, and partials.
- The JSON manifest declares a validated slug, display name, version, description, and supported template files. Theme files are not Blood code and cannot invoke arbitrary functions.
- Ship the existing classic appearance as the default `classic` theme and a starter theme as a second installed theme.
- Allow admins to create a theme from the starter scaffold and edit its approved template/CSS files through Appearance. Validate slugs, file names, and writes; prohibit path traversal and writes outside a theme directory.

### Template language and safe rendering

- Use a small documented syntax: `{{site.title}}` for escaped substitutions, `{{{post.content}}}` for the allowlisted sanitized-content slot, `{{> partial/header}}` for partials, and `{{#each posts}}...{{/each}}` for bounded loops over known collections (posts, comments, categories). Ordinary substitutions are HTML-escaped by default.
- Raw HTML is available only through an explicit safe-content slot for already-sanitized BloodPress post content; ordinary user fields never bypass escaping. Sanitize post content to allow only `p`, `br`, `strong`, `em`, `b`, `i`, `ul`, `ol`, `li`, `blockquote`, `code`, `pre`, `h1`–`h6`, and `a` with `href`/`title`; allow links only with relative, `http`, or `https` URLs. Strip all other tags and attributes, including scripts, style, event handlers, and SVG.
- Resolve templates in this fallback order: `front-page` → `home`/`archive`/`single`/`page` → `singular` → `index`, with dedicated category/tag/author/search and `404` templates where present. Missing files fall back to the active theme's `index` and then the bundled classic theme.
- Restrict includes to the current theme and reject recursive include loops or excessive render depth.
- Preserve current routes and query-based permalinks while rendering their correct contexts through the new engine.

### Appearance manager

- List installed themes and show metadata and active state. Provide an authenticated preview URL that renders the chosen installed theme without changing the active theme or affecting public visitors.
- Activate a theme by storing its validated slug in BloodPress options; activation is atomic from the serving app's perspective and falls back to classic if the configured theme becomes invalid.
- Create a starter theme and edit only recognized templates/styles. No PHP execution.

## 3. Compiled Blood extensions/plugin manager

- Define a compile-time registry of BloodPress extension descriptors: stable id, name, version, description, declared capabilities, and lifecycle/handler dispatch.
- A plugin's code is compiled into the BloodPress executable. Adding a new plugin requires a Blood package/registry change and rebuild/restart; there is no runtime source or binary upload.
- Persist activation state in `bp_options` as `bloodpress_plugin_<id>_active`. Only registered plugins can be toggled. Disabled plugins' registered handlers/hooks/routes must not run; invalid or missing IDs return a clear error.
- The admin Plugins screen shows compiled extensions, version, description, capabilities, and active state, with activate/deactivate actions and confirmation/notice feedback.
- Include one small sample extension to validate discovery, lifecycle, and activation gating. Integrate extension callbacks with the existing hooks facility through explicit compiled dispatch, rather than pretending a database string can dynamically call arbitrary code.

## Shared security and errors

- Admin routes require a valid BloodPress session and one-time CSRF nonces. Generate 24 random bytes per nonce, store only the token digest with user/action/expiry in SQLite, expire after two hours, and consume on successful verification.
- Escape user-controlled output in admin, theme, and API contexts; validate MIME, slugs, template names, extension IDs, and request sizes at boundaries.
- Fail closed on malformed multipart bodies, invalid theme manifests/templates, missing plugin registrations, path escapes, and persistence failures. Return suitable HTTP statuses instead of silently presenting success.
- Never delete an arbitrary path. Media deletion removes only a registered attachment under the uploads root; theme deletion is outside this scope (themes can be deactivated, not deleted through the UI).

## Data and migrations

- Store attachment metadata in the existing `bp_posts`/`bp_postmeta` tables and add indexes needed for media queries using additive, repeatable migrations.
- Store the active theme and plugin states in `bp_options`; do not create redundant activation tables.
- Keep existing BloodPress database files readable and preserve posts, users, comments, terms, and options during upgrades.

## Verification and acceptance criteria

### Media
- Multipart parser tests: valid file, malformed boundary, missing field, oversized payload, disallowed MIME/extension, filename traversal, and binary bytes preservation.
- HTTP: unauthorized upload rejected; authorized upload creates an attachment; media list shows it; registered file URL serves bytes/content type; delete removes the record and file; restart preserves database/files.

### Themes
- Unit tests for escaping, partial lookup, recursion limits, hierarchy precedence/fallback, malformed templates, and path traversal rejection.
- HTTP: active theme renders home/single/page/archive/404; activating starter changes output; creating/editing a theme persists across restart; invalid theme selection falls back safely.

### Extensions
- Unit tests for registry uniqueness, activation persistence, unknown IDs, and disabled-handler gating.
- HTTP: Plugins screen lists the sample extension; activate/deactivate changes its observable behavior; restart preserves the activation state.

### Whole app
- `blood check`, full `blood test`, and native build must pass.
- End-to-end install/login, then media/theme/plugin flows verified over HTTP on port 8090.
- Update README and in-product help to distinguish BloodPress-native themes and compiled Blood extensions from PHP BloodPress compatibility.

## Implementation order

1. Media data model, bounded multipart parser, storage/serving, admin UI, REST endpoints, tests.
2. Theme manifest/renderer/hierarchy, migrate classic templates, theme admin/creation/editor, tests.
3. Compiled extension registry/lifecycle, Plugins admin UI, sample extension, tests.
4. Documentation, integrated full build/test/HTTP verification, and leave the BloodPress setup page open on port 8090.
