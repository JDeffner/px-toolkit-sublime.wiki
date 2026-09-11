# Development and testing

## Build and checks

From the repository root:

```text
python -m unittest discover -s tests -v
python -m compileall -q lib plugin.py
python scripts/ci_protocol.py
python scripts/build_package.py
```

The output is `dist/LSP-px.sublime-package`. Build resources exclude the test profile, downloaded tools, fixtures, and development scripts. Archive metadata and line endings are normalized for repeatable builds.

Standalone Python runs pure tests and skips editor-only tests. Native tests must run inside Sublime with the LSP dependency installed. CI uses SublimeText/UnitTesting on Windows, Linux, and macOS.

The protocol runner uses the actual pinned server and synthetic fixtures. Some checks assert nonempty navigation or edit results; others only show that a request was accepted. Success does not prove that every feature has useful output in every mod.

## Local Windows integration

Use the isolated portable profile created by `scripts/setup_sublime_test.py`. Follow the checked-out repository's `docs/VALIDATION.md` for LSP bootstrap and local `editor-config.json` paths. Do not install the development harness into your normal editor profile.

`scripts/editor_integration.py` exercises real editor commands and server sessions. With CK3 and Tiger configured, it includes invalid-property, fix, clear, and cancel checks. It also checks playset-driven and manual restart from an HTML report, including indexing a newly added parent definition.

## Release evidence

Use the checked-out revision's validation record and CI results. Existing successful CI runs do not validate later uncommitted changes. Broad CK3/Tiger workflows were exercised locally on Windows; the CI editor suite covers a smaller set of behaviors.

Before a stable public release, complete visual checks of completion, hover, hints, colors, and DDS hovers. In-game correctness, very large total-conversion performance, and Package Control acceptance are separate checks.

## Contributing

The [contribution guide](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/CONTRIBUTING.md) covers development setup, the code map, source-write safeguards, verification, and pull requests. Contributions use GPL-3.0-or-later. No response or release deadline is guaranteed; maintainer handover proposals are welcome.
