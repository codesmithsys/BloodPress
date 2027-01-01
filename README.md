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

- **Persistent SQLite database** (`bloodpress.db`, WAL mode) with 9 BloodPress core tables:
  `bp_options`, `bp_users`, `bp_usermeta`, `bp_posts`, `bp_postmeta`, `bp_terms`,
  `bp_term_taxonomy`, `bp_term_relationships`, `bp_comments`.
- **First-run setup wizard** at `/setup`: creates the administrator and sets
  `blogname` + `bp_installed` once; install guard prevents reinstalling.
- **Argon2id password hashing** via `crypto.awslc` (AWS-LC FFI), 16-byte random salt
  from `std.sys.Random`; stored as `argon2:<hex salt>:<hex derived key>`.
- **Public frontend**: `/` (published posts) and `/post/{id}` (post + approved comments),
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

`blood check` passes and `blood test` passes 7/7 tests, including an Argon2
hash/verify round-trip over AWS-LC and SQLite-backed CRUD tests.

## Not yet implemented

`/bp-admin` dashboard, login/session cookies, `/bp-json` REST API, post editor,
media uploads, plugins/themes, hooks, and template engine.
