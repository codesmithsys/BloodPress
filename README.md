# BloodPress

**BloodPress rewritten in Blood** (https://github.com/anomalyco/blood) — a native-compiling,
GC-free language with ownership checking and built-in HTTP, SQL, and crypto libraries.

## Run it

Requires Blood 0.0.29 with the Windows toolchain (Clang, lld-link, Windows SDK):
```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\Blood\bin;$env:Path"
blood pkg lock
blood check
blood test
blood build bloodpress.main -o bloodpress.exe
.\bloodpress.exe
```

Then open **http://localhost:8090/setup** to install the site (BloodPress-style
five-minute setup: site title, admin username, email, password).

## What works today

- **Persistent SQLite database** (`bloodpress.db`, WAL mode) with 12 BloodPress core tables:
  `bp_options`, `bp_users`, `bp_usermeta`, `bp_posts`, `bp_postmeta`, `bp_terms`,
  `bp_term_taxonomy`, `bp_term_relationships`, `bp_termmeta`, `bp_hooks`,
  `bp_comments`, and `bp_nonces`.
- **First-run setup wizard** at `/setup`: creates the administrator and sets
  `blogname` + `bp_installed` once; install guard prevents reinstalling.
- **Argon2id password hashing** via `crypto.awslc` (AWS-LC FFI), 16-byte random salt
  from `std.sys.Random`; stored as `argon2:<hex salt>:<hex derived key>`.
- **Public frontend**: `/` (published posts), `/?p=ID` (post + approved comments),
  `/?page_id=ID` (pages), plus category/tag/author/search archives and feeds,
  served as `text/html; charset=utf-8` with proper 404 responses.
- **Domain modules**: options, posts, comments, terms/taxonomies, users with
  BloodPress's five-role hierarchy (`can()` rejects unknown roles).

## Layout

| File | Role |
|---|---|
| `package.blood`, `package.lock` | Manifest, dependencies (`sql`, `sql.sqlite`, `http`, `crypto`, `crypto.awslc`), capability grants |
| `main.blood` | Composition root: provides live services, migrates DB, serves port 8090 |
| `db.blood` | Core schema migration |
| `config.blood` | `bp_options` get/set/count |
| `posts.blood` | Post CRUD, published listing, slugify |
| `comments.blood` | Comment creation, approval listing, moderation |
| `terms.blood` | Terms, taxonomies, object relationships |
| `users.blood` | User registration, Argon2 authentication, role checks |
| `auth.blood` | Argon2id hash/verify helpers |
| `site.blood` | HTTP service: `/`, `/post/{id}`, `/setup`, HTML rendering |

## Verification

`blood check` passes and `blood test` passes 10/10 tests, including Argon2
hash/verify over AWS-LC, SQLite-backed CRUD, digest nonce issue/consume, and
default-theme resolution.

## URLs and rebrand

BloodPress uses `bp`/`bloodpress` naming throughout:

- Admin: `/bp-admin/` (login at `/bp-login.php`)
- REST API: `/bp-json/bp/v2/`
- Content root: `bp-content/` (themes and uploads)
- Database prefix: `bp_`

Databases created by earlier `wp_`-prefixed builds migrate automatically on
startup: tables are renamed in place, `_wp_*` post-meta keys and `wp-content/`
paths are rewritten, and old indexes are dropped — posts, users, comments, and
media are preserved. The legacy `/wp-admin`, `/wp-login.php`, and `/wp-json`
URLs are intentionally no longer served.

## What works today

Admin dashboard, post/page editor, comment moderation, categories/tags,
settings, profiles, login/session cookies, media upload/library with registered
file serving, RSS/Atom feeds, and the `/bp-json` REST API are implemented and
verified over HTTP.

## Still in progress

- The safe `{{…}}` template engine and full theme hierarchy. The Classic theme
  currently renders through the built-in Blood layout while its packaged
  manifest/CSS live under `bp-content/themes/classic/`.
- The Appearance manager (preview/create/edit themes) and the Starter theme.
- Compiled Blood extension/plugin management.
- Media delete/REST completion and one-time CSRF enforcement on every admin form.
