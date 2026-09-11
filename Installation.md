# Installation

1. Install **LSP** through Package Control. Use LSP **2.13 or newer** and Sublime Text **build 4200 or newer**. Restart Sublime if LSP was installed after this package.
2. Until a public Package Control listing exists, build with `python scripts/build_package.py` and copy `dist/LSP-px.sublime-package` into Sublime's **Installed Packages** directory. Use Preferences → Browse Packages to locate the adjacent directory. For development, clone into `Packages/LSP-px`; that exact package name is required. Do not install both forms.
3. Run **Paradox: Setup** from the command palette. Detect or set your CK3 `game/` folder and, optionally, the logs folder containing generated script documentation.
4. Open your mod folder, containing `descriptor.mod`, and open a script under `common/` or `events/`. The server downloads on first use, then indexes in the background. The status bar shows when it is ready.
5. Optionally run **Paradox: Enable Semantic Highlighting** and choose the **Paradox** color scheme. This toggle affects all LSP servers. Inlay hints are enabled for the CK3 window; use LSP's inlay-hint toggle to hide them.
6. Run **Paradox: Install Tiger**, save your changes, then **Paradox: Run Tiger Validation** for deep CK3 checks. This is separate from the LSP's lightweight diagnostics.

The managed server is pinned to **px-lsp 0.3.4**, from toolkit **v0.4.3**. Downloads are verified against SHA-256 hashes and extracted into `Package Storage/LSP-px`, never executed inside the packed package. Existing installations work offline. Node.js 18+ is the runtime minimum; use a maintained Node release. Windows x64 can download the upstream bundled runtime when Node is absent. Linux/macOS need an installed Node runtime. Set `px.node_path` if Sublime cannot find it.

Windows x64 has been exercised locally with the real editor and CK3 installation. CI checks are configured for Windows, Linux and macOS; consult the workflow results and [validation record](Development-and-testing) before treating another platform as verified. Automatic Tiger installation supports Windows/Linux x64. Other architectures and macOS require a separately installed `ck3-tiger` through `px.tiger_path`.
