# Authoring and validation

Localization and definition/GUI edits stay in buffers until you save. Existing dirty buffers take precedence over disk. Localization finds exact definitions in the requested language, including replace files and unsaved new buffers, before selecting a new override destination. Multiple editable sites use a destination picker. Returned source edits are checked against the source snapshot, translated from UTF-16 offsets, applied as one undo operation, and refused when stale. Localization saves use UTF-8 with BOM, preserve existing versions/comments and reject malformed or duplicate keys within a target file. Parent/vanilla localization overrides go into the editable mod's `localization/replace/` folder. Matching sibling files are preferred for new keys.

To author another language, invoke `px_localization` with `language` or `choose_language: true`, or change `settings.locLanguage`. This edits localization text; it does not provide machine translation. Templates are schema/example-derived starting points: fill their placeholders and validate with Tiger.

Tiger validates **saved files**. Unsaved files prevent a new run. A rejected replacement leaves the current run active; a valid replacement cancels it. Results use their own output panel and underlines, are cancelled/superseded coherently, and preserve results for other editable mods. The adapter accepts `.px-toolkit/ck3-tiger.conf` or an existing root `ck3-tiger.conf`; otherwise it supplies configured parent descriptors. LSP and Tiger support code/glob suppression and `# px:ignore CODE` / `# px:ignore-next-line CODE` annotations. Neither validator guarantees in-game behavior.


## Choosing a localization destination

The writer first looks for exact definitions in the requested language. This includes existing replace files and open buffers that have not yet been saved. If several editable files define the key, choose a destination from the picker. Only a key without an editable definition needs a new file. This lets you edit an existing French translation while keeping English as the reference language.

## Replacing a Tiger run

If a replacement run is rejected because a mod buffer is dirty or its root is invalid, the existing run continues. A valid replacement cancels the previous run. The cancel command stops the active run and clears running status.
