# Authoring and validation

Open a saved file in the editable mod before running an authoring command. With several mods open, the active file selects the target mod. Package writers protect parent and vanilla files; create an override in your own mod instead.

## Edit or create localization

1. Place the cursor on a localization key in a script, or select the key.
2. Run **Paradox: Edit / Create Localization**. Check the key in the prompt, especially if it contains dots.
3. If several editable definitions exist, select the destination file.
4. Enter the text and review the changed buffer.
5. Save the localization file when the result is correct. The writer uses UTF-8 with BOM.

The command edits text; it does not translate it automatically. To write a different language, run **Paradox: Edit Localization in Another Language** and enter the language name, such as `french`. You can keep English as `settings.locLanguage` while editing an existing French definition.

To read localization beside a script, run **Paradox: Open Localization Side by Side**, confirm the key, and select its source. An already-open source is cloned into the other group, sharing the same buffer. The earlier screenshot below was arranged manually.

![Event source on the left and its English localization on the right](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/localization-split-view.png)

**Paradox: Preview Localization Text** accepts comma-separated keys and opens the returned text in a native browser/report. It is a text preview, not an in-game rendering.

### How the destination is selected

The writer first finds exact definitions in the requested language, including replace files and unsaved open buffers. Several editable sites produce a destination picker. For a new key, matching sibling files are preferred. Parent or vanilla overrides go into the editable mod's `localization/replace/` directory.

Existing dirty buffers take priority over disk. The writer preserves versions and comments and rejects malformed or duplicate keys within a target file. Check the language header and destination before saving.

## Create a mod or definition

**Paradox: New Mod** asks for the parent directory, folder name, display name, and supported CK3 version. It creates the scaffold and opens its project in a new window. It refuses to overwrite an existing target. Add the mod to the CK3 launcher separately when ready to playtest.

To create a definition in an existing mod:

1. Run **Paradox: Create Definition** from a file in that mod.
2. Select the definition kind, or enter it if it is absent from the list.
3. Enter a script identifier. Event identifiers need `namespace.number`.
4. Review the new `px_<identifier>.txt` buffer in the folder selected by the schema. Fill all template fields.
5. Save, then validate with Tiger.

Templates come from the server's schema and examples. They are starting points, not guaranteed complete game content. An existing target is not overwritten. Open it and use **Paradox: Edit Definition Property** instead. **Paradox: Inspect Definition Schema** shows the available fields and values.

Open `descriptor.mod` for descriptor completion and hover, or run **Paradox: Descriptor Validation Report**. Use **Paradox: Create Mod Descriptor** when an editable mod lacks one.

## Edit GUI source

1. Open a `.gui` file in the editable mod.
2. Run **Paradox: Inspect GUI Widget** and select a source widget to inspect its properties.
3. Run **Paradox: Edit GUI Widget Property**, select the widget and property, and enter a raw GUI value. Include quotes when the value is a string. An empty value removes the property.
4. Review the buffer change, save it, and test the interface in CK3.

The command palette also provides **Paradox: Insert Child GUI Widget**, **Paradox: Duplicate GUI Widget**, **Paradox: Delete GUI Widget**, and **Paradox: Copy GUI Widget Source**. Copy puts the source on the clipboard. The other operations edit the buffer. Use Undo to reverse a source edit before saving.

See [Features](Features#inspect-gui-structure) for the inspector and static-layout limits.

## Source-edit safeguards

Localization, definition, and GUI writes stay in buffers until you save. Returned source edits are checked against the source snapshot, use UTF-16 positions, and apply as one undo operation. If you edit the source while a picker or form is open, the command may refuse the stale change. Reopen the command against the current buffer rather than discarding newer work.

## Validate saved files with Tiger

1. Install Tiger as described in [Installation](Installation#install-tiger).
2. Save all dirty buffers in the target mod.
3. Run **Paradox: Run Tiger Validation** from a file in that mod.
4. Read the Tiger output panel. Use **F4** to move through results.
5. Fix the source, save, and run validation again. Use **Paradox: Cancel Tiger Validation** to stop an active run.

![Tiger output reporting an intentional unknown property and incomplete-fixture warnings](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/tiger-validation.png)

This example deliberately contains an invalid property. Its extra encoding, texture, and localization warnings come from the incomplete test mod. LSP diagnostics and Tiger results are separate: a clean LSP panel does not mean Tiger has checked the saved files.

Tiger checks **saved files**. Unsaved files prevent a new run. A rejected replacement leaves an existing run active; a valid replacement cancels it. Results are only published if the checked source still matches, and results for other editable mods are retained.

Set `px.tiger_run_on` to `"save"` for debounced validation after saving, or leave its default `"manual"`. The timeout defaults to 180 seconds. Increase `px.tiger_timeout_seconds` if a valid large-mod run needs more time.

The adapter accepts `.px-toolkit/ck3-tiger.conf` or an existing root `ck3-tiger.conf`; otherwise it supplies the configured parent descriptors. LSP and Tiger support code/glob suppression and `# px:ignore CODE` / `# px:ignore-next-line CODE` annotations. Replace `CODE` with the reported diagnostic code and suppress only an understood finding.

Neither validator proves in-game correctness. Test the saved mod in CK3 after the editor checks pass.
