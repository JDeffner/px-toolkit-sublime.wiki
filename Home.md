# CK3 modding with LSP-px

LSP-px connects Sublime Text 4 to the Paradox Language Server. It provides navigation, completion, diagnostics, localization editing, and tools for CK3 scripts and GUI source.

This wiki describes the development version. The managed server is px-lsp 0.3.4. Existing release candidates may not contain the latest adapter fixes. Check the package revision before relying on new behavior.

## Maintenance and project takeover

I don't use Sublime Text regularly, so anyone interested is welcome to take over this project's maintenance. I'll still try to fix issues when I have time, but the [main Paradox Modding Toolkit](https://github.com/JDeffner/paradox-modding-toolkit) will always be my priority. If you'd like to take over, please [open an issue](https://github.com/JDeffner/px-toolkit-sublime/issues) so we can arrange the handover.

## Documentation

- [Installation](Installation): requirements, first setup, and offline use.
- [Projects and dependencies](Projects-and-dependencies): editable mods, game files, and parent mods.
- [Settings](Settings): all server and adapter options.
- [Authoring and validation](Authoring-and-validation): localization, source edits, and Tiger.
- [Features](Features): supported features and limits.
- [Troubleshooting](Troubleshooting): startup, indexing, configuration, and validation problems.
- [Development and testing](Development-and-testing): builds, tests, and release checks.

The package is not affiliated with Paradox Interactive. It reads game data from your installation and does not distribute game files.

## License and project policies

This package uses **GPL-3.0-or-later**, matching the main toolkit. See the [license grant](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/COPYRIGHT) and [full license](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/LICENSE).

Read the [contribution guide](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/CONTRIBUTING.md), [support policy](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/SUPPORT.md), and [Code of Conduct](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/CODE_OF_CONDUCT.md) before participating. They describe the volunteer maintenance schedule and how to propose a handover.

Report vulnerabilities through [GitHub private reporting](https://github.com/JDeffner/px-toolkit-sublime/security/advisories/new), following the [security policy](https://github.com/JDeffner/px-toolkit-sublime/blob/e2e9a03e850cdad5f23d945ad6ca5e78593b3ef1/SECURITY.md). Do not put exploit details in public issues.

These policy links identify the revision introduced in [PR #1](https://github.com/JDeffner/px-toolkit-sublime/pull/1). Repository templates and policies become the default after that PR is merged.
