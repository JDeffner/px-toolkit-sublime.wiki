# Projects and dependencies

## Save a mod project

1. Open the directory containing `descriptor.mod` with **File > Open Folder**.
2. Open a saved script from the mod so package commands have an active mod context.
3. Use **Project > Save Project As** and store the project beside or inside the mod.
4. Add project overrides using the complete example in [Settings](Settings).

A typical mod has `descriptor.mod` at its root, scripts below `common/` or `events/`, GUI files below `gui/`, and localization below `localization/<language>/`. Opening only a loose text file does not establish the same project context.

## Editable mods

Open your mod folder in Sublime. The package uses `descriptor.mod` to identify mod roots. It does not recursively turn an entire mod collection into a workspace. Use `settings.modPath` or `settings.workspaceMods` for an unconventional layout.

In a window with several editable mods, the active file selects the mod for authoring commands. `modPath` remains the default root. Use one game per window.

## Parent mods

Set `settings.parentPaths` for shared dependencies, in load order with the base first. Relative server settings resolve against the first project folder.

For dependencies specific to a mod, run **Paradox: Open Dependency Playset**. Edit and save `.px-toolkit/playset.json`:

```json
{
  "parents": ["../base_mod", "../compatibility_mod"]
}
```

Playset paths resolve against the mod directory. `parents` must be an array of nonempty path strings. A string such as `"../base_mod"` without square brackets is invalid.

Parent mods and vanilla are read-only context for package writers. A parent remains protected when its folder is also open in the project or is nested inside an editable root. Sublime itself still lets you edit a file directly; this protection applies to package authoring commands.

## Updates

The package watches mod and dependency files for external creates, edits, and deletes. It does not normally poll vanilla. `px.watch_interval_seconds` controls the polling interval and must be a finite number of at least one second.

Playset and schema changes restart the server, including when an HTML report has focus. Invalid playsets are rejected before replacing a running watcher or restarting the session. Fix the file and save it again.

See [Settings](Settings) for a complete `.sublime-project` example and all options.

## Check what the server sees

Run **Paradox: Index Health** to inspect resolved paths. Use **Paradox: Mod Inventory** for indexed mod content, **Paradox: Override Winners** for definitions that replace others, and **Paradox: Browse Definition Dependencies** with the cursor on a definition to follow its dependencies.

These commands open searchable lists. Choose **Read report** for a longer view or **Open source** where a source location is available. A completed index can still contain missing references or invalid scripts; run validation separately.

## Mod-local configuration

**Paradox: Open Mod Calendar** opens or creates `.px-toolkit/calendar.json`. A mod-local calendar takes priority over the server's calendar setting. **Paradox: Open Schema Overlay** opens or creates `.px-toolkit/schema.json` for additional schema entries. New files start in an editor buffer; review and save them before relying on the configuration.

Adding a folder or dependency in Sublime does not register the mod with the CK3 launcher or publish it to the Workshop. Configure the game's playset separately for an in-game test.
