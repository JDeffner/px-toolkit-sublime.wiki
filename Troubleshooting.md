# Troubleshooting

## No server features

Check that LSP 2.13 or newer is installed and restart Sublime if you installed it after LSP-px. Open a saved script inside an editable mod, then run **Paradox: Index Health**, **LSP: Troubleshoot Server**, or **LSP: Toggle Log Panel**.

Check that `gamePath` points to CK3's `game` folder. If syntax was not assigned, verify the mod root and use the Paradox syntax command when appropriate. Unrelated text and YAML files are not automatically treated as mod files.

![Index Health used to check the server version and indexing state](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/index-health.png)

## Download or runtime failure

Check network access for first installation. Set `px.node_path` if Node cannot be found, or use `px.server_command` for an existing offline server. Linux and macOS need an installed Node runtime.

Do not bypass a checksum failure. For a damaged managed installation, close Sublime, move the specific version directory under `Package Storage/LSP-px` aside, and restart. Keep unrelated package storage intact.

## An update failed or the wrong version starts

Automatic update failures are logged in Sublime's console. A complete cached server remains usable when discovery, download, or extraction fails. This fallback does not automatically roll back a server that starts and then encounters a runtime or protocol error.

Run **Paradox: Choose LSP Version** to select a supported cached version. Check the restarted version in **Paradox: Index Health**. Choose **Automatic updates** to remove the pin and enable update checks again.

If an explicit pin is unavailable, the package reports an error. It does not silently start another version. Check both the saved project and global settings for `px.server_version`. Also check `px.server_command`: a custom command bypasses the managed version picker policy. See [Settings](Settings#server-selection-order).

## Colors or hints look wrong

Check the LSP semantic-highlighting and inlay-hint settings. Scope hints also need `settings.scopeInlayHints: true`. Localization hints require resolvable localization keys. Missing game or logs paths reduce the available knowledge.

Older candidates had an incomplete Paradox color scheme. Update the package for the corrected dark scheme, or select a built-in scheme such as Mariana. The server uses a plain square as the hover badge when a client does not support VS Code icons. This is expected in Sublime; it is not a missing font.

## Localization opens in the wrong pane

The current candidate opens an already-open localization file in the other group. On older candidates, drag the localization tab into the other group. Pane changes do not save buffer edits. The earlier screenshot in [Authoring and validation](Authoring-and-validation) uses a manual arrangement.

## Missing parent data or invalid playset

Use a JSON object with an array, for example `{"parents":["../base_mod"]}`. Do not use a single string or null. Playset paths are relative to the mod; relative server settings use the first project folder.

Fix and save the playset. If necessary, run **Paradox: Restart Server / Rebuild Index**. This works with an HTML report focused. Reload must finish before new parent definitions become available.

## Refused edit

Package writers protect dependency and vanilla files. Write an override in the editable mod instead. For localization, check the selected language, filename, header, and duplicate entries. For a stale source message, reopen the command against the current buffer.

## Tiger does not start or results look old

Save every dirty buffer in the target mod. Check `px.tiger_path` and the output panel. A rejected rerun leaves the current validator running; use the cancel command to stop it. Results are published only when the checked source still matches. Save and rerun after edits.

## Reporting an issue

Include the package revision, Sublime build, LSP client version, px-lsp server version from Index Health, operating system, relevant settings, and the smallest example that reproduces the issue. State whether the problem comes from LSP diagnostics, Tiger, or a package command. Remove private paths and mod content you do not want to share.
