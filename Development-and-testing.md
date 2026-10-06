# Development and testing

## Build and checks

From the repository root:

```text
python -m unittest discover -s tests -v
python -m compileall -q lib plugin.py
python scripts/ci_protocol.py
python scripts/ci_protocol.py --latest
python scripts/build_package.py
```

The output is `dist/LSP-px.sublime-package`. Build resources exclude the test profile, downloaded tools, fixtures, and development scripts. Archive metadata and line endings are normalized for repeatable builds.

Standalone Python runs pure tests and skips editor-only tests. Native tests must run inside Sublime with the LSP dependency installed. CI uses SublimeText/UnitTesting on Windows, Linux, and macOS.

The default protocol runner uses the actual bootstrap server and synthetic fixtures. The `--latest` run discovers and tests the current stable server; an offline fallback does not count as a latest-release check. Some checks assert nonempty navigation or edit results; others only show that a request was accepted. Success does not prove that every feature has useful output in every mod.

## Local Windows integration

Use the isolated portable profile created by `scripts/setup_sublime_test.py`. Follow the checked-out repository's `docs/VALIDATION.md` for LSP bootstrap and local `editor-config.json` paths. Do not install the development harness into your normal editor profile.

`scripts/editor_integration.py` exercises real editor commands and server sessions. With CK3 and Tiger configured, it includes invalid-property, fix, clear, and cancel checks. It also checks playset-driven and manual restart from an HTML report, including indexing a newly added parent definition.

## Release evidence

Use the checked-out revision's validation record and CI results. Existing successful CI runs do not validate later uncommitted changes. Broad CK3/Tiger workflows were exercised locally on Windows; the CI editor suite covers a smaller set of behaviors.

Before a stable public release, complete visual checks of completion, hover, hints, colors, and DDS hovers. In-game correctness, very large total-conversion performance, and Package Control acceptance are separate checks.

## Contributing

The [contribution guide](https://github.com/JDeffner/px-toolkit-sublime/blob/main/CONTRIBUTING.md) covers development setup, the code map, source-write safeguards, verification, and pull requests. Contributions use GPL-3.0-or-later. No response or release deadline is guaranteed; maintainer handover proposals are welcome.

## Release review, 6 October 2026

Release 0.1.0 uses px-lsp 0.3.8 from toolkit v0.5.5 (prerelease). The unchanged implementation was checked on 0.1.0-rc.3. Standalone Python passed 61 tests and skipped 23 native tests. All 84 tests passed inside Sublime 4200. The live editor passed all 26 CK3/Tiger workflows with the bundled Node 24.18.1 runtime. A clean managed install selected 0.3.8, and an offline restart retained it.

The baseline and managed protocol checks passed on 0.3.8. The minimum supported 0.3.4 also passed. The smoke client now declares versioned workspace edits and checks actual rename ranges, text, document versions, and symbol kinds, including unsaved buffers. This resolves the earlier 0.3.6 smoke-test failure.

The corrected Paradox scheme and adjacent-pane source opening passed native regression tests. Test-package installation now replaces the complete archive in one step to prevent temporary resource-loading errors. Close the isolated editor before using `--install` on Windows, where an open archive can be locked. The server's square hover badge is an intentional fallback for clients without VS Code icons.

DDS hovers displayed the expected texture and checkerboard transparency. RGB, HSV, and hex swatches rendered correctly. Clicking a swatch opened the native format picker; RGB-to-HSV conversion and Undo changed and restored the expected source. Localization, constant, and scope hints were readable without overlapping source text.

All six [platform jobs](https://github.com/JDeffner/px-toolkit-sublime/actions/runs/37404272645) passed on the final 0.1.0 revision `ef129bb822f8f5fe8b5e33f3590063e76bad4176`: core/protocol and native Sublime tests on Windows, Linux, and macOS. The CI-built Linux package has the same SHA-256 as the local release package. CI uses the job token for GitHub API metadata requests to avoid shared anonymous rate limits. The package is now a normal release; the toolkit dependency retains its separate prerelease status. See the [release procedure](https://github.com/JDeffner/px-toolkit-sublime/blob/main/docs/RELEASING.md) and [validation record](https://github.com/JDeffner/px-toolkit-sublime/blob/main/docs/VALIDATION.md).

## Maintaining screenshots

The wiki keeps its images under `images/`. The captures use a synthetic mod, hide mouse pointers and text carets, and crop the title and status bars. The current screenshot set was captured on px-lsp 0.3.5 with Mariana and the package's semantic rules; localization panes were arranged manually. The corrected scheme and pane placement have since passed native tests. The captures show feature output, not in-game acceptance.

When a command or supported version changes, check its page, screenshot caption, settings reference, and troubleshooting entry together. Verify every image and internal link in a rendered preview before updating the public wiki.
