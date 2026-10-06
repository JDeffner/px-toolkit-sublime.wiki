# Installation

## Requirements

| Component | Requirement |
| --- | --- |
| Editor | Sublime Text 4, build 4200 or newer |
| LSP client | The separate **LSP** package, version 2.13 or newer |
| Game | A local CK3 installation for game definitions and references |
| Runtime | Node.js 18 or newer; use a maintained release |
| Deep validation | Optional `ck3-tiger`, separate from the language server |

Windows x64 can download the upstream bundled Node runtime when Node is absent. Linux and macOS need an installed Node runtime. Set `px.node_path` if Sublime cannot find it.

## Install the package

1. Install **LSP** through Package Control.
2. Download `LSP-px.sublime-package` from the [GitHub release](https://github.com/JDeffner/px-toolkit-sublime/releases/tag/v0.1.0-rc.3).
3. In Sublime, use **Preferences > Browse Packages**. Open the adjacent **Installed Packages** directory and copy `LSP-px.sublime-package` into it.
4. Restart Sublime. This is also necessary when LSP was installed after LSP-px.

The package is not yet listed in Package Control. To build from source, run `python scripts/build_package.py` in the repository root; the package is written under `dist/`. For development, clone into `Packages/LSP-px` using that exact directory name. Use either the packed package or the source checkout, not both.

Open the command palette with **Ctrl+Shift+P** on Windows/Linux or **Command+Shift+P** on macOS. Search for `Paradox:`. The same commands are under **Tools > Paradox Modding**.

![Command palette filtered to Paradox commands](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/command-palette.png)

## Set up the game and mod

1. Run **Paradox: Setup**.
2. Choose **Detect CK3 and script-doc paths**. If detection fails, choose **Set CK3 game folder** and enter the directory ending in `game`, not the launcher directory.
3. Optionally set the script-doc logs folder. Bundled knowledge is used when generated documentation is unavailable.
4. Open your mod folder with **File > Open Folder**. It should contain `descriptor.mod`. Open a saved script under `common/` or `events/`.
5. Use **Project > Save Project As** to save a `.sublime-project`. This gives project settings and version pins a persistent home.
6. Wait for the server download and indexing to finish. Run **Paradox: Index Health** to check the server version and resolved settings. **Indexing: No** means the indexing pass has finished; it does not mean the mod is error-free.

![Setup menu with path detection, version selection, and Tiger installation](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/setup.png)

![Index Health report showing server version 0.3.5 and completed indexing](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/index-health.png)

Definition counts depend on the installed game and mod. They do not need to match the screenshot. If no server starts, follow [Troubleshooting](Troubleshooting).

## Configure the editor display

Run **Paradox: Enable Semantic Highlighting (all LSP servers)** if you want semantic colors. This changes the LSP setting for all servers. Inlay hints are enabled for the CK3 window by default; use LSP's inlay-hint toggle to hide them. Inferred scope hints also require `settings.scopeInlayHints: true`.

The Paradox color scheme defines its own dark background and syntax colors. The earlier screenshot set uses Mariana with the package's semantic color rules. See [Troubleshooting](Troubleshooting#colors-or-hints-look-wrong).

Formatting on save is optional and is not enabled by this package. Configure it through the editor/LSP settings if required.

## Server updates and rollback

By default, the managed installer checks GitHub for a newer stable server at startup or restart. Downloads are verified against the release asset's SHA-256 digest. Each version has its own directory under `Package Storage/LSP-px`; a running session keeps its current server until restarted. Package grammars and descriptor metadata update with LSP-px, separately from the server.

To choose a version:

1. Run **Paradox: Choose LSP Version**.
2. Select a supported stable version, 0.3.4 or newer. Cached versions are available offline.
3. Wait for verification and the automatic restart. Check the result with **Paradox: Index Health**.

![Server picker showing Automatic updates, available 0.3.6, and cached versions](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/server-versions.png)

The selection is saved in the current saved project, or in global package settings if no saved project is open. A failed download leaves settings and the running session unchanged. Choose **Automatic updates** to clear the pin and enable update checks again.

An exact `px.server_version` pin takes priority over `px.auto_update_server`. A custom `px.server_command` takes priority over both. Availability in the picker is not proof that a version passed all adapter checks. See the dated [release review](Development-and-testing#release-review-6-october-2026).

## Offline and manual use

This candidate uses **px-lsp 0.3.8** from the **toolkit v0.5.5 prerelease** as its tested baseline. Automatic updates choose this baseline or a newer stable server at startup or restart; the older stable release does not replace it. Other future prereleases are not selected automatically. Downloads are checked against SHA-256 hashes and kept in separate version directories under `Package Storage/LSP-px`. Running sessions keep their server until restarted. Offline, rate-limited, or failed updates retain the newest complete cached installation. With no cache, the package downloads the baseline. Set `px.auto_update_server` to `false` to keep the cached version without update checks; with no cache, this still installs the baseline. An explicit version pin takes priority. Syntax grammars and descriptor metadata update with the Sublime package, separately from the server. The first download still needs network access. An unavailable explicit pin reports an error instead of silently choosing another version.

For a separately downloaded server, open **Preferences > Package Settings > LSP-px > Settings** and add a `px` object to the user settings. Replace these example paths with existing files:

```json
{
  "px": {
    "server_command": ["C:/Tools/node/node.exe", "C:/Tools/px-lsp/dist/server.js", "--stdio"]
  }
}
```

Run **Paradox: Restart Server / Rebuild Index** after changing the command. Keep the server distribution's companion data files in place. Manual servers must report px-lsp 0.3.4 or newer.

## Install Tiger

Run **Paradox: Install Tiger** for deep validation. Automatic installation supports Windows/Linux x64. On macOS and other architectures, install `ck3-tiger` separately and set `px.tiger_path` to its executable. Follow [Authoring and validation](Authoring-and-validation#validate-saved-files-with-tiger) for the save, run, and fix cycle.
