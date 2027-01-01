# BloodPress Theme Engine Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single hard-coded public layout with a safe BloodPress-native theme format, template hierarchy, preview, and admin theme editor.

**Architecture:** Keep HTML/CSS theme files beneath a fixed themes root and load only paths declared in a validated `bloodpress-theme.json` manifest. Store the installed-theme catalog and active slug in SQLite, avoiding unrestricted directory enumeration. Render through a context-specific resolver and bounded Handlebars-like parser; all substitutions escape by default and only `post.content` may use the explicit sanitized raw slot. The existing classic layout becomes the bundled `classic` theme; `starter` is a second theme.

**Tech Stack:** Blood 0.0.29, `std.sys.Fs.read_regular_bounded_nofollow`, `std.sys.Fs.write_atomic`, `std.path`, SQLite, `http` routes, inline Blood tests.

## Global Constraints

- A theme is a directory under `bp-content/themes/<slug>/` with a `bloodpress-theme.json` manifest, HTML template files, optional `style.css`, and partials.
- Template syntax: `{{site.title}}`, `{{{post.content}}}`, `{{> partial/header}}`, `{{#each posts}}...{{/each}}`.
- Ordinary substitutions are HTML-escaped; raw HTML is permitted only for already-sanitized BloodPress post content.
- Resolve the template hierarchy: `front-page` → `home`/`archive`/`single`/`page` → `singular` → `index`; category/tag/author/search and `404` templates override general templates when present.
- Missing active-theme files fall back to that theme's `index`, then bundled `classic`.
- Includes are confined to the current theme; reject recursion, excessive depth, undeclared templates, and path traversal.
- Admin theme mutations require a valid session and one-time CSRF nonce; no PHP execution.

---

### Task 1: Define template context and parser tests

**Files:**
- Create: `template.blood`
- Test: inline Blood tests in `template.blood`

**Interfaces:**
- `TemplateValue { key: str, value: str, safe_html: bool }`.
- `TemplateContext { site_title: str, site_description: str, page_title: str, post: Option<PostView>, posts: Vec<PostView>, categories: Vec<TermView>, comments: Vec<CommentView> }`.
- `PostView` and collection view structs contain only fields that theme templates may read; inside `{{#each posts}}`, `post.*` resolves to the current `PostView`.
- `render(source: str, context: TemplateContext, partials: [(str, str)]) -> str` returns rendered HTML or a typed template error.
- `sanitize_content(input: str) -> str` removes disallowed HTML tags/attributes, permits only the spec's text-formatting/list/link tags, and permits links only with relative, `http`, or `https` URLs.

- [ ] **Step 1: Add tests for literal text, escaped placeholders, approved raw content, unknown keys, partials, loop iteration, malformed directives, and loop nesting limits**

Use concrete `TemplateContext` fixtures with `site_title = "A < B"`, safe post content `"<p>ok</p>"`, two post rows, and one header partial. Assert exact rendered strings:

```blood
assert render("<h1>{{site.title}}</h1>", context, [])? == "<h1>A &lt; B</h1>"
assert render("{{{post.content}}}", context_with_safe_content, [])? == "<p>ok</p>"
assert render("{{#each posts}}<p>{{post.title}}</p>{{/each}}", two_posts, [])? == "<p>First</p><p>Second</p>"
```

Also assert raw substitution of `site.title`, unknown keys, malformed/unclosed blocks, recursive partials, depth over 8, and a partial named `../../outside` are rejected. Add sanitizer cases that preserve allowed `<p>/<strong>/<a href="https://…">`, strip `<script>`, `onclick`, `style`, SVG, and reject `javascript:` and protocol-relative URLs.

- [ ] **Step 2: Run `blood test --engine native` and confirm the new tests fail**

- [ ] **Step 3: Implement a bounded deterministic parser**

Parse only the four documented constructs. Resolve variable paths from the explicit context allowlist; escape regular values with `bloodpress.bp.esc`; permit raw output only when the resolved value is flagged safe and the path is exactly `post.content`. Resolve partial names against a preloaded per-theme map; cap template bytes at 256 KiB, partial depth at 8, and each loop collection at 100 items. Unknown constructs return a rendering error, not raw text.

- [ ] **Step 4: Run `blood check` and all tests; ensure parser tests pass**

- [ ] **Step 5: Commit**

```powershell
git add template.blood
git commit -m "feat: add safe BloodPress template renderer"
```

### Task 2: Add theme manifest, catalog, and fixed-root file access

**Files:**
- Create: `themes.blood`
- Modify: `db.blood`
- Create: `bp-content/themes/classic/bloodpress-theme.json`
- Create: `bp-content/themes/classic/index.html`
- Create: `bp-content/themes/classic/single.html`
- Create: `bp-content/themes/classic/page.html`
- Create: `bp-content/themes/classic/archive.html`
- Create: `bp-content/themes/classic/404.html`
- Create: `bp-content/themes/classic/partials/header.html`
- Create: `bp-content/themes/classic/partials/footer.html`
- Create: `bp-content/themes/classic/style.css`
- Create: equivalent starter-theme files under `bp-content/themes/starter/`
- Test: inline Blood tests in `themes.blood`

**Interfaces:**
- `Theme { slug: str, name: str, version: str, description: str, templates: Vec<str>, active: bool }`.
- `themes.list()`, `themes.get(slug)`, `themes.activate(slug)`, `themes.create_from_starter(slug, name)`, `themes.read_template(slug, declared_name)`.
- Add `bp_themes(slug PRIMARY KEY, name, version, description, manifest_json, installed_at)`; use `bp_options` for `bloodpress_active_theme`.

- [ ] **Step 1: Add failing manifest/catalog tests**

Test valid manifest, duplicate slug, invalid slug, absolute and traversal template names, undeclared template access, active fallback for missing/corrupt slug, and starter creation idempotency behavior.

- [ ] **Step 2: Run tests and confirm the catalog APIs fail**

- [ ] **Step 3: Implement manifest validation and bounded file access**

Store canonical slugs in `bp_themes`; do not enumerate arbitrary filesystem folders. Resolve every path by joining the constant themes root and validated slug, normalize it, require `std.path.is_under_in(std.path.host_flavor(), resolved, theme_root)`, and read using `read_regular_bounded_nofollow` with a 256 KiB per-file cap. Seed/register classic and starter idempotently during migration.

- [ ] **Step 4: Create classic and starter template assets**

Move the current header/navigation/footer/CSS and public post/comment markup into declared theme templates. Starter must render a visibly distinct but functional header, post loop, single/page view, archive, 404, and comments layout.

- [ ] **Step 5: Run `blood check` and tests; verify both manifests and all declared files load**

- [ ] **Step 6: Commit**

```powershell
git add themes.blood db.blood bp-content/themes
git commit -m "feat: add BloodPress theme packages and catalog"
```

### Task 3: Implement BloodPress-style hierarchy and migrate frontend routes

**Files:**
- Modify: `template.blood`
- Modify: `themes.blood`
- Modify: `theme.blood`
- Modify: `site.blood`
- Test: inline Blood tests for resolver + frontend HTTP checks

**Interfaces:**
- `resolve_template(context_kind: str, archive_kind: Option<str>) -> str` returns the ordered list's first declared/available theme template.
- `render_page(context: TemplateContext, template_name: str) -> str` loads template and current-theme partials, then renders with `template.render`.
- `theme.style(slug)` returns a declared stylesheet only.

- [ ] **Step 1: Add resolver tests**

Test front page preference, home/archive/single/page/singular/index fallback ordering, category/tag/author/search overrides, and 404 fallback, including active-theme file missing then classic fallback.

- [ ] **Step 2: Implement resolver and view-context creation**

Map existing `/?p=`, `/?page_id=`, category/tag/author/search, root, and not-found routes to explicit context kinds. Use the active theme, validate it on each request, and fall back to classic when invalid.

- [ ] **Step 3: Replace hard-coded calls in `site.blood` with theme rendering**

Keep HTTP routes and query-based permalinks unchanged. Do not interpolate database fields directly in `theme.blood`; build a `TemplateContext` and send it to the renderer.

- [ ] **Step 4: Add public stylesheet route**

Add `GET /bp-content/themes/{slug}/style.css`, require an installed slug and declared stylesheet, serve `text/css; charset=utf-8`, reject path-like slugs, and set an explicit cache policy.

- [ ] **Step 5: Verify all frontend page contexts over HTTP**

Install a fresh database and check root, single post, page, category, search, author, tag, and 404 each render their expected active-theme template; corrupt active slug and confirm classic fallback.

- [ ] **Step 6: Run compiler/tests and commit**

```powershell
blood check
blood test --engine native
git add template.blood themes.blood theme.blood site.blood
git commit -m "feat: render frontend through theme hierarchy"
```

### Task 4: Build Appearance theme manager, preview, creation, and editor

**Files:**
- Modify: `admin.blood`
- Modify: `site.blood`
- Modify: `themes.blood`
- Test: inline route tests and live HTTP checks

**Interfaces:**
- `GET /bp-admin/themes.php`: authenticated installed-theme cards, active badge, Preview, Activate, Create Theme.
- `POST /bp-admin/themes.php`: action `activate` or `create`, validated form nonce, validated `slug`/`name`.
- `GET /bp-admin/theme-editor.php?theme=<slug>&file=<declared>`: authenticated editor for declared HTML/CSS only.
- `POST /bp-admin/theme-editor.php`: nonce-protected write via `Fs.write_atomic`; no manifest editing and no unrecognized filename.
- Preview is an authenticated query param `bp_theme_preview=<slug>` used only for the requesting admin and does not change the global active option.

- [ ] **Step 1: Add failing tests for activation, permission, nonce, invalid theme slug, preview isolation, and editor path allowlist**

- [ ] **Step 2: Implement admin views and POST actions**

Use the existing admin shell. Escape all names, descriptions, slugs, paths, and textarea content. Issue and consume separate action-bound nonces for activation, creation, and edits. Creating a theme copies only the starter's declared file set and inserts a validated catalog row. Editing writes only declared `.html` files or `style.css` atomically beneath that slug's folder.

- [ ] **Step 3: Wire theme routes and preview context**

Add authenticated routes and pass the preview theme only to the current admin render context. Public requests always read the active-theme option.

- [ ] **Step 4: Verify through HTTP and restart**

Create a theme in the UI, edit an index template/style, preview it, activate it, and verify public output changes. Verify another anonymous session and restart show only the globally active theme. Verify path traversal and missing/wrong nonce do not write files.

- [ ] **Step 5: Run `blood check`, full tests, build, then commit**

```powershell
blood check
blood test --engine native
blood build bloodpress.main -o bloodpress.exe
git add admin.blood site.blood themes.blood
git commit -m "feat: add Appearance theme manager and editor"
```

### Task 5: Document native theme contract and verify integration

**Files:**
- Modify: `README.md`
- Create: `docs/themes.md`

- [ ] **Step 1: Document manifest schema and exact syntax**

Include a complete manifest and example `index.html`, `single.html`, partial, and `style.css`, plus hierarchy order, escaping rules, raw-content restriction, limits, paths, and PHP incompatibility.

- [ ] **Step 2: Run complete checks**

Run `blood check`, `blood test --engine native`, native build, and HTTP smoke cases from Task 4.

- [ ] **Step 3: Commit**

```powershell
git add README.md docs/themes.md
git commit -m "docs: describe BloodPress-native themes"
```
