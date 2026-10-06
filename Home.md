# CK3 modding with LSP-px

LSP-px connects Sublime Text 4 to the Paradox Language Server. Use it to write CK3 scripts, follow definitions, edit localization, inspect GUI source, and run validation.

This wiki describes [LSP-px 0.1.0-rc.3](https://github.com/JDeffner/px-toolkit-sublime/releases/tag/v0.1.0-rc.3). The package and server have separate versions. This release uses px-lsp 0.3.8 from the toolkit v0.5.5 prerelease. Managed servers use that tested baseline or a newer stable release unless you pin another supported version. See [Installation](Installation) for the update and rollback controls.

![CK3 event source with syntax colors and localization hints in Sublime Text](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/editing-overview.png)

## Start here

1. Follow [Installation](Installation) to install LSP-px, set the game folder, and check Index Health.
2. Save a [project](Projects-and-dependencies) for your mod and its dependencies.
3. Try [completion, navigation, and reports](Features).
4. Follow [Authoring and validation](Authoring-and-validation) to edit localization, create definitions, and check saved files with Tiger.

Use [Settings](Settings) for configuration and [Troubleshooting](Troubleshooting) when a command does not work. [Development and testing](Development-and-testing) records the release checks and known issues.

## Scope and release status

This adapter supports CK3. Event relationships, dynasty data, and GUI layouts use native lists and reports. It does not render a live game interface or provide a graphical designer.

The 0.1.0-rc.3 release review includes native tests, live CK3/Tiger workflows, protocol checks, and visual checks of DDS previews, color conversion, and hints. The screenshots show Sublime 4200 with px-lsp 0.3.5, not a certification of every supported version or platform. See the dated [release review](Development-and-testing#release-review-6-october-2026).

Screenshots use a synthetic example mod and Mariana with the package's semantic color rules. Mouse pointers and text carets are hidden. The title and status bars are cropped. The localization example uses manually arranged panes. These presentation choices do not change the feature output.

## Maintenance and project takeover

I do not plan much further development of this Sublime Text package. My focus is the [main Paradox Modding Toolkit](https://github.com/JDeffner/paradox-modding-toolkit). I may fix bugs when time allows, but there is no planned feature or release schedule. Contributions are welcome. If you want to maintain this package, please [open an issue](https://github.com/JDeffner/px-toolkit-sublime/issues) to arrange a handover.

## License and project policies

The package uses **GPL-3.0-or-later**. See the [license grant](https://github.com/JDeffner/px-toolkit-sublime/blob/main/COPYRIGHT) and [full license](https://github.com/JDeffner/px-toolkit-sublime/blob/main/LICENSE). Read the [contribution guide](https://github.com/JDeffner/px-toolkit-sublime/blob/main/CONTRIBUTING.md), [support policy](https://github.com/JDeffner/px-toolkit-sublime/blob/main/SUPPORT.md), and [Code of Conduct](https://github.com/JDeffner/px-toolkit-sublime/blob/main/CODE_OF_CONDUCT.md) before participating.

Report vulnerabilities through [GitHub private reporting](https://github.com/JDeffner/px-toolkit-sublime/security/advisories/new), following the [security policy](https://github.com/JDeffner/px-toolkit-sublime/blob/main/SECURITY.md). Do not put exploit details in public issues.

The package is not affiliated with Paradox Interactive. It reads game data from your installation and does not distribute game files.
