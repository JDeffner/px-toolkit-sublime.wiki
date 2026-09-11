# Projects and dependencies

## Editable mods

Open your mod folder in Sublime. The package uses `descriptor.mod` to identify mod roots. It does not recursively turn an entire mod collection into a workspace. Use `settings.modPath` or `settings.workspaceMods` for an unconventional layout.

In a window with several editable mods, the active file selects the mod for authoring commands. `modPath` remains the default root. Use one game per window.

## Parent mods

Set `settings.parentPaths` for shared dependencies, in load order with the base first. Relative server settings resolve against the first project folder.

For dependencies specific to a mod, edit `.px-toolkit/playset.json`:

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
