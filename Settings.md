# Settings

Open **Preferences > Package Settings > LSP-px > Settings**. Server settings live under `settings`; adapter settings live under `px`. Project overrides belong under `settings.LSP.LSP-px` in your `.sublime-project`:

```json
{
  "folders": [{"path": "."}],
  "settings": {
    "LSP": {
      "LSP-px": {
        "settings": {
          "gamePath": "C:/Games/Crusader Kings III/game",
          "parentPaths": ["../base_mod"],
          "hoverDetail": "full",
          "scopeInlayHints": true
        },
        "px": {"tiger_run_on": "manual"}
      }
    }
  }
}
```

Project values override global values; defaults fill omitted server fields. Relative server paths resolve against the first project folder. `descriptor.mod` identifies editable mod roots; set `modPath`/`workspaceMods` explicitly for an unconventional layout. `modPath` remains the stable default root while commands select the mod containing the active document. One game is supported per window. Parent folders, including playset parents and nested dependencies, and vanilla are read-only context for package writers, though Sublime itself still allows opening/editing files normally.

| Server setting | Default / choices |
| --- | --- |
| `gameId` | `"ck3"`; this adapter currently supports CK3 only |
| `gamePath` | `null`; CK3 `game/` directory |
| `logsPath` | `null`; generated CK3 script-doc logs, otherwise bundled knowledge is used |
| `modPath` | `null`; detect default editable mod |
| `workspaceMods` | `[]`; detect editable roots from open folders |
| `parentPaths` | `[]`; dependency roots, base first |
| `locLanguage` | `"english"`; reference/display language |
| `completionMode` | `"minimal"`, `"examples"`, `"names"` |
| `hoverDetail` | `"compact"`, `"standard"` (default), `"full"` |
| `texturePreviewBackground` | `"checkerboard"` (default), `"dark"`, `"light"`, or `"#RRGGBB"`; DDS hover background, requires px-lsp 0.3.5+ |
| `scopeInlayHints` | `false`; inferred scope annotations |
| `indexAssets` | `true`; graphics definition/reference indexing |
| `calendar` | `null`, or `{ "epoch": 1, "after": "AD", "before": "BC" }`; optional twelve `months` names |
| `diagnosticsIgnore` | `[]`; ignored diagnostic codes |
| `diagnosticsIgnorePatterns` | `[]`; ignored workspace-relative globs |
| `diagnosticsVanilla` | `false`; diagnostics on opened vanilla files |
| `tracePerf` | `false`; server timing logs |

All seventeen settings are forwarded as a complete resolved object through the server's custom configuration notification. Path, language and asset changes rebuild the index. Completion/hover/diagnostic preferences update live. Mod-local `.px-toolkit/calendar.json` takes precedence over calendar settings. Playsets require a JSON object whose `parents` value is an array of nonempty path strings. Invalid playsets are rejected before replacing a running watcher or restarting the session. Playset/schema changes restart the server even when an HTML report has focus; the package owns a cancellable polling watcher for external mod/dependency creates, edits and deletes. Vanilla is not polled. Increase `px.watch_interval_seconds` for a large dependency tree; it must be a finite number of at least 1.

| Adapter setting | Meaning |
| --- | --- |
| `server_command` | Exact argument array for a manual/offline server; bypass managed installation |
| `auto_update_server` | Default `true`: check for newer stable servers on startup/restart. `false` reuses the newest complete cache, or installs the bootstrap if no cache exists |
| `server_version` | Default `null`: follow the update policy. An exact supported version such as `"0.3.4"` pins that server |
| `node_path` | Explicit Node executable |
| `heap_mb` | `null`: upstream policy, half RAM bounded to 2048–4096 MiB; explicit range 512–32768 |
| `storage_dir` | Override server cache directory |
| `data_dir` | Override parent of the server's `ck3/` data directory |
| `detect_syntax` | Automatic scoped assignment, default true |
| `excluded_mods` | Excluded editable roots |
| `inlay_hints` | Enable hints when the server connects, default true |
| `watch_interval_seconds` | Mod/dependency polling interval, default 3 |
| `tiger_path` | Separately installed Tiger executable |
| `tiger_run_on` | `"manual"` (default) or `"save"` |
| `tiger_timeout_seconds` | Default 180 |
| `require_descriptor` | Show a missing-descriptor status for explicit roots, default false |

Semantic highlighting, completion presentation, signature help, diagnostics styling and formatting on save are LSP/editor settings. For example, set `lsp_format_on_save` in syntax/project preferences if desired. The package does not silently enable formatting on save.


`watch_interval_seconds` must be a finite number of at least 1. Process launch settings require a server restart. See [Projects and dependencies](Projects-and-dependencies) for playset validation and protected roots.

## Global and project settings

The user package settings file has top-level `settings` and `px` objects. In a `.sublime-project`, put those objects inside `settings.LSP.LSP-px`, as shown above. Merge changes into existing objects rather than adding duplicate JSON keys.

Save the project before choosing a server version if you want the pin to apply only to that project. The version picker otherwise saves globally. **Automatic updates** clears `server_version` and sets `auto_update_server` to `true`.

## Server selection order

1. A nonempty `server_command` uses that exact command and bypasses managed installation.
2. An exact `server_version` selects that version, including a cached older version.
3. With no pin, `auto_update_server` selects the automatic update or cache policy.

A pin is different from turning updates off: a pin selects one exact version, while disabling updates uses the newest complete cached version. Changes to the command, Node path, memory limit, or version require a restart. The version picker restarts the server after a successful selection.

See [Installation](Installation#server-updates-and-rollback) for the picker and [Troubleshooting](Troubleshooting) for download failures. Process startup, completion display, semantic highlighting, and formatting controls belong to different settings layers; changing `hoverDetail` does not change the editor's color scheme.
