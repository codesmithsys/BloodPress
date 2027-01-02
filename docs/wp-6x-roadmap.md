# BloodPress → WordPress 6.x Parity Roadmap

This is a multi-phase, multi-month effort. Each phase is independently shippable.

## Phase A — Content lifecycle (foundation)
- [x] Post statuses: draft, pending, private, publish, trash (future/scheduled pending)
- [x] Revisions (restorable snapshots) — autosave pending
- [ ] Post locking (edit lock in postmeta)
- [x] Trash/restore workflow
- [ ] Sticky posts, post formats

## Phase B — Permalinks & routing
- [x] Pretty permalink structure (%postname%) via General Settings
- [ ] Rewrite rule engine (date/category/tag prefixes)
- [x] Custom permalink per post (slug)
- [ ] Redirect on slug change

## Phase C — Media
- [x] Physical delete + REST endpoints
- [ ] Image sizes/thumbnails (requires image decode/encode)
- [ ] Featured images, galleries, oEmbed
- [ ] Media library grid, alt text/captions UI
- [ ] Media editing (crop/rotate)

## Phase D — Users & auth
- [x] Registration (subscriber role)
- [ ] Password reset token/email delivery, email verification
- [ ] Application passwords, 2FA hooks
- [ ] Granular capabilities beyond 5 roles
- [ ] User meta UI

## Phase E — Navigation & widgets
- [ ] Navigation menus + locations
- [ ] Sidebar widgets + widget areas
- [ ] Block-based widgets

## Phase F — REST API completeness
- [ ] Media CRUD, terms CRUD, users CRUD
- [ ] Revisions, autosaves, search endpoint
- [ ] Batch requests, _embed, _fields
- [ ] Plugins/themes/settings REST

## Phase G — Admin UX
- [ ] Dashboard widgets, screen options, help tabs
- [ ] Quick/bulk edit, inline editing
- [ ] List table pagination/sort/filter

## Phase H — System
- [ ] wp-cron / scheduled tasks
- [ ] Transients/object cache
- [ ] HTTP API (remote requests)
- [ ] wp_mail (email)
- [ ] i18n/l10n
- [ ] Import/export (WXR)
- [ ] Site health, privacy (GDPR export/erase)

## Phase I — Block editor (largest)
- [ ] Block editor (Gutenberg) — or keep classic editor as default
- [ ] Block registration, block patterns, template parts
- [ ] Full site editing

## Out of scope (by design)
- PHP plugin/theme compatibility
- Runtime code upload/execution