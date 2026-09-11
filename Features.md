# Features and limits

The LSP supplies context completion and snippets, hover documentation, signature help, definitions, references, document/workspace symbols, guarded rename, lightweight diagnostics and code actions, folding, full semantic tokens, inlay hints, hover source links, color swatches/presentation conversion, and document formatting where its providers support the file type.

Script, localization, GUI, descriptor, info and embedded datafunction grammars come from the matching upstream release. Syntax detection is restricted to recognized files in configured game/mod/dependency roots. Unrelated `.txt` and YAML files keep their syntax. Explicit syntax selections are respected; **Use Paradox Syntax** provides an override. The `_*.info` grammar does not imply script-provider parity.

Use standard **LSP:** commands for navigation, rename, formatting, references and code actions. All extra commands are under **Paradox:** and Tools → Paradox Modding:

| Area | Native tools |
| --- | --- |
| Documentation | Scope at cursor, contextual snippets, complete generated snippet catalog/export, searchable Examples Wiki |
| Index | Health and resolved settings, mod inventory, dependencies, override winners, localization coverage |
| Localization | Create/edit keys, choose duplicate editable sites, split source view, text preview, explicit alternate-language command argument |
| Events | Relationships, event details and vocabulary, definition value options, theme-banner paths |
| Dynasties | Dynasty/house/member data and source navigation |
| GUI | Widget outline, effective properties/provenance, dependency and static-layout reports, palette preview data, save-value snapshots |
| GUI editing | Set/remove property, insert child, duplicate/delete widget, copy widget source |
| Authoring | New mod scaffold, descriptor completion/hover/validation/creation, schema-driven definition templates and property edits |
| Configuration | Open/create mod calendar, dependency playset and schema overlay |
| Validation | Tiger install/run/cancel, optional debounced runs on save, separate underlines and F4 result navigation |

Project-level reports refresh after debounced index changes. Cursor and GUI snapshot reports should be reopened after editing. Quick panels remain searchable; large reports display the first 500 entries and link to source where the server supplies locations.


## Limits

- Provider guards remain upstream: rename is restricted to supported mod-owned script identifiers. GUI/localization initiation, inherited/vanilla identifiers and named graphics assets are not made renameable by this package.
- Formatting is the server's script document formatter. No range/on-type formatter, broad style controls, or equivalent GUI/localization formatter is added.
- No call/type hierarchy, implementation/declaration/type-definition provider, semantic selection ranges, document highlights, document-link provider, code lenses, file-rename reference updates, or general refactoring provider exists in the pinned server.
- GUI layouts and save values are static data. There is no native JavaScript/canvas designer, live game renderer, debugger, event execution, or runtime scope inspection. Ironman/binary saves remain unsupported.
- Theme-banner/texture paths are navigable. This package does not add DDS conversion, a graphical dynasty/event canvas, a coat-of-arms editor, Workshop publishing, or an arbitrary color picker. DDS image hover rendering still needs a visual acceptance check.
- Signature help, completion richness and localization resolution depend on the server's knowledge and the loaded game/mod context. Missing game/log paths reduce available information.
