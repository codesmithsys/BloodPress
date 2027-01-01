# BloodPress Compiled Extensions and Plugin Manager Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a safe plugin manager for Blood extensions compiled into the BloodPress executable, with persistent activation state and an observable sample extension.

**Architecture:** Keep the extension registry static and compile-time. Each descriptor has a stable ID and descriptive metadata; explicit Blood code dispatches lifecycle and hook behavior for each registered extension. Store activation flags in `bp_options`, validate every requested ID against the registry, and gate extension effects on active state. The admin Plugins screen manages activation only; new plugin source requires a Blood package/registry edit and rebuild/restart.

**Tech Stack:** Blood 0.0.29, existing `sql.Db` / `bp_options`, existing HTTP admin shell and nonce service, compiled Blood modules, inline Blood tests.

## Global Constraints

- A plugin's code is compiled into the BloodPress executable; adding a plugin requires a package/registry change and rebuild/restart.
- There is no runtime source/binary upload and no dynamic execution of database callback strings.
- Plugin activation is stored in `bp_options` as `bloodpress_plugin_<id>_active`.
- Only registered, validated IDs may be activated or deactivated.
- Disabled plugin handlers/hooks/routes must not run.
- Admin state-changing routes require a valid BloodPress session and one-time, action-bound CSRF nonce.
- The Plugins screen must disclose declared capabilities and distinguish compiled extensions from installable PHP plugins.

---

### Task 1: Define static extension descriptors and activation storage

**Files:**
- Create: `plugins.blood`
- Modify: `config.blood`
- Test: inline Blood tests in `plugins.blood`

**Interfaces:**
- `Extension { id: str, name: str, version: str, description: str, capabilities: Vec<str> }`.
- `plugins.list() -> Vec<Extension>` returns only statically compiled descriptors.
- `plugins.get(id: str) -> Option<Extension>` refuses unknown IDs.
- `plugins.is_active(id: str) -> bool needs { sql.Db } fails { sql.Error }` reads `bloodpress_plugin_<id>_active`.
- `plugins.set_active(id: str, enabled: bool) needs { sql.Db, std.sys.Clock } fails { sql.Error }` first validates the ID against the compile-time registry, then stores `1` or `0`.

- [ ] **Step 1: Add failing tests**

Test registry includes the sample ID exactly once; unknown ID has no descriptor and cannot be activated; registered activation defaults false; enable persists true; disable persists false; unknown activation request returns a typed error instead of creating an arbitrary option.

- [ ] **Step 2: Run `blood test --engine native` and confirm failures**

- [ ] **Step 3: Implement the immutable registry and validated activation functions**

Use a closed list/enum or explicit match for IDs. Never build a callable name from user/database text. Use `bloodpress.config.get/set` for persisted active flags.

- [ ] **Step 4: Run `blood check` and full tests**

Expected: descriptor and activation tests pass; existing role/auth/content tests remain green.

- [ ] **Step 5: Commit**

```powershell
git add plugins.blood config.blood
git commit -m "feat: add compiled extension registry"
```

### Task 2: Implement explicit compiled hook dispatch and sample extension

**Files:**
- Create: `plugins/sample.blood`
- Modify: `plugins.blood`
- Modify: `hooks.blood`
- Modify: `theme.blood`
- Test: inline Blood tests in `plugins.blood` and `plugins/sample.blood`

**Interfaces:**
- `plugins.apply_filter(hook_name: str, value: str) -> str needs { sql.Db } fails { sql.Error }` dispatches only known compiled callbacks whose registered plugin is active.
- `plugins.dispatch_action(hook_name: str) needs { sql.Db } fails { sql.Error }` dispatches known active callbacks in declared priority order.
- The `sample` extension implements one observable filter, `bloodpress.site.footer`, adding a small sample-extension label only while active.

- [ ] **Step 1: Add failing activation-gating tests**

Assert inactive sample leaves footer input unchanged; active sample adds its marker exactly once; unknown hook/callback strings execute nothing; deactivation removes the marker again.

- [ ] **Step 2: Run targeted/full tests and confirm the behavior fails**

- [ ] **Step 3: Implement match-based compiled dispatch**

Map `(hook_name, registered callback ID)` to statically compiled Blood functions. Keep DB `bp_hooks` metadata informational/ordering only; do not invoke arbitrary callback names from rows. Enforce hook ordering from the registered descriptor table and cap callback count per dispatch.

- [ ] **Step 4: Integrate the sample filter with the frontend footer**

Call the filter at the existing footer render boundary and handle a database error by rendering the unmodified safe footer, never by failing the whole public page.

- [ ] **Step 5: Run `blood check` and tests for enabled/disabled behavior**

- [ ] **Step 6: Commit**

```powershell
git add plugins.blood plugins/sample.blood hooks.blood theme.blood
git commit -m "feat: dispatch active compiled extension hooks"
```

### Task 3: Replace the Plugins stub screen with the authenticated manager

**Files:**
- Modify: `site.blood`
- Modify: `admin.blood`
- Modify: `plugins.blood`
- Test: HTTP tests for `/bp-admin/plugins.php`

**Interfaces:**
- `GET /bp-admin/plugins.php`: authenticate session; render each compiled extension's name, version, description, declared capabilities, active state, and a nonce-protected action form.
- `POST /bp-admin/plugins.php`: accept only `plugin_id`, `action=activate|deactivate`, and nonce; authenticate, consume action-bound nonce, validate registry membership, then update activation state.
- Unknown plugin IDs return 404/400 and do not modify options; missing/invalid nonce returns 403; no file upload or arbitrary install route exists.

- [ ] **Step 1: Add failing route/auth/nonce tests**

Assert anonymous GET redirects to login, authenticated GET lists the sample extension and its capabilities, anonymous POST is refused, invalid nonce is refused, unknown ID is refused, valid activation/deactivation changes the active state and notice.

- [ ] **Step 2: Run tests to establish they fail against the current nonfunctional Plugins screen**

- [ ] **Step 3: Implement manager page and post action**

Replace the current static `admin_plugins` screen with the extension list; add POST handler with exact field allowlist and escaped output. Issue a nonce per plugin/action and consume it on mutation.

- [ ] **Step 4: Verify through live HTTP**

Log in, view Plugins, activate sample, confirm the public footer changes; deactivate, confirm the footer no longer includes the marker; restart, confirm activation state persists.

- [ ] **Step 5: Commit**

```powershell
git add site.blood admin.blood plugins.blood
git commit -m "feat: add compiled plugin manager"
```

### Task 4: Document extension lifecycle and verify whole application

**Files:**
- Modify: `README.md`
- Create: `docs/extensions.md`

- [ ] **Step 1: Document adding a compiled extension**

Include descriptor fields, compile-time registry entry, how to add a statically dispatched hook callback, capability review, rebuild/restart requirements, activation behavior, and the explicit lack of PHP/runtime plugin compatibility.

- [ ] **Step 2: Run full verification**

Run `blood check`, `blood test --engine native`, native build, then end-to-end install/login/plugin activation/deactivation/restart checks.

- [ ] **Step 3: Commit**

```powershell
git add README.md docs/extensions.md
git commit -m "docs: explain compiled BloodPress extensions"
```
