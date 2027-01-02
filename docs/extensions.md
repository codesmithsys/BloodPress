# Compiled BloodPress Extensions

BloodPress does not support runtime PHP plugins or arbitrary code uploads. Extensions
are **compiled into the `bloodpress` executable** and activated through the database.

## Adding an extension

1. Create a module (e.g. `plugins/myext.blood`) with a stable ID and any
   statically dispatched callbacks.
2. Add a descriptor to `plugins.registry()` in `plugins.blood`:
   ```blood
   v.push(Extension {
       id: "myext".clone(),
       name: "My Extension".clone(),
       version: "0.1.0".clone(),
       description: "What it does.".clone(),
   })
   ```
3. Declare capabilities in `plugins.capabilities(id)`.
4. Add match-based dispatch in `plugins.apply_filter` / `plugins.dispatch_action`
   for the hooks your extension implements. Never invoke callback names read
   from the database.
5. Rebuild and restart: `blood build bloodpress.main -o bloodpress.exe`.
6. Activate from **Plugins** in the admin (or set `bloodpress_plugin_<id>_active=1`
   in `bp_options`).

## Activation

Activation state lives in `bp_options` as `bloodpress_plugin_<id>_active` (`1`/`0`).
Only IDs present in the compile-time registry can be activated; unknown IDs are
rejected and create no option row. Disabled extensions' callbacks do not run.

## Hooks

- `apply_filter(hook_name, value) -> str` — transforms a string value (e.g.
  `bloodpress.site.footer`).
- `dispatch_action(hook_name)` — runs side effects in priority order.

Database `bp_hooks` rows are informational/ordering only and are never executed
as code.

## Sample extension

The bundled `sample` extension appends `<!-- bloodpress-sample-extension -->` to
the site footer while active, demonstrating the filter dispatch path.