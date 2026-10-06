# Features and limits

Use **Paradox:** commands for package tools and standard **LSP:** commands for definitions, references, symbols, rename, code actions, and formatting. Feature results depend on the selected server, indexed game data, and file type.

## Complete and navigate scripts

Open a script inside the configured mod. Type part of an effect or trigger name to get context-sensitive suggestions. Use the editor's completion command if suggestions are not already visible, then select the entry you need.

![Context completion offering character effects in an event](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/completion.png)

Hover over a known identifier to read documentation and scope information. Follow a source link to open the definition. Use LSP's definition and reference commands to navigate supported identifiers. Rename is limited to supported mod-owned script identifiers; it is not a general text replacement.

![Hover documentation for add_gold with scope information and source links](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/hover-documentation.png)

The LSP also provides signature help, document/workspace symbols, folding, semantic tokens, inlay hints, diagnostics, and code actions where supported. Localization hints show resolved text beside references. Use **Paradox: Inspect Scope at Cursor** to inspect the inferred script scope. These are static results, not live game state.

Script, localization, GUI, descriptor, info, and embedded datafunction grammars come with the package. Automatic syntax selection applies to recognized files in configured game/mod/dependency roots. Unrelated text and YAML retain their syntax. Explicit choices are respected; **Paradox: Use Paradox Syntax** provides a manual override. The `_*.info` grammar does not imply script-provider parity.

## Preview textures and convert colors

Hover over a supported `.dds` path to see the decoded texture, dimensions, format, and source link. The preview resolves mod files before parent and game files. Set `texturePreviewBackground` to `checkerboard`, `dark`, `light`, or a hex color to inspect transparency.

Click an inline color swatch to open Sublime's **Change color format** picker. Select RGB, HSV, HSV360, hex, or an available untagged form. The edit changes the source text and supports normal Undo. This converts the notation of the current color; it is not an arbitrary color picker.

Localization hints show resolved text beside keys. Constant hints show the value of `@name` uses. Enable `scopeInlayHints` to show inferred scope names beside scope-changing blocks. Long localization previews are shortened so they do not fill the editor row.

## Find snippets and examples

**Paradox: Insert Snippet** shows snippets for the current context. **Paradox: Browse All Generated Snippets** opens the searchable catalog. Choose an entry, then a variant, to insert its template and fill the placeholders. **Paradox: Export Generated Snippets** opens the catalog in a new JSON buffer. Save that buffer if you want to keep the export.

![Searchable catalog of generated snippets from the indexed game context](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/snippet-catalog.png)

**Paradox: Examples Wiki** searches examples and documentation supplied by the server. This is a command inside Sublime, separate from this GitHub user guide. Available entries depend on the loaded knowledge and game context.

## Read project reports

| Command | Use |
| --- | --- |
| **Paradox: Index Health** | Check the server version, index state, and resolved settings |
| **Paradox: Mod Inventory** | Browse indexed content in the active mod |
| **Paradox: Localization Coverage** | Inspect localization coverage |
| **Paradox: Override Winners** | Inspect definitions that win over other sources |
| **Paradox: Browse Definition Dependencies** | Inspect dependencies at the cursor |
| **Paradox: Modifier Display Formats** | Browse modifier display-format data |
| **Paradox: Reload Script Docs** | Reload the configured script documentation |

Most reports start as searchable lists. Select an item to inspect nested data, **Read report** for the longer view, or **Open source** where a source location exists. Use **Back** inside nested lists; Escape closes the picker. Large reports display at most the first 500 entries, while the quick panels remain searchable.

Project reports refresh after debounced index changes. Reopen cursor and GUI snapshot reports after editing.

## Follow events and dynasties

Run **Paradox: Event Relationships** from a mod file. Browse **Nodes** for events and **Edges** for their relationships, or choose **Read report**.

![Event relationship browser showing two events and one edge](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/event-relationships.png)

**Paradox: Inspect Event** asks for an event ID. **Paradox: Event Vocabulary** browses event vocabulary, **Paradox: Browse Values for a Definition** asks for a value, and **Paradox: Resolve Event Theme Banner** asks for a theme. Results can include source paths, but the package does not add a graphical event canvas or DDS converter.

**Paradox: Browse Dynasties** provides dynasty, house, and member data with source navigation where available. It is a native data browser, not a graphical family-tree editor.

## Inspect GUI structure

Open a `.gui` file and run **Paradox: GUI Widget Outline** to browse its structure. **Paradox: Inspect GUI Widget** first asks for a source widget, then shows its effective properties and layout data.

![Native GUI inspector showing the selected window and property collections](https://raw.githubusercontent.com/wiki/JDeffner/px-toolkit-sublime/images/gui-inspector.png)

Use **Paradox: GUI Dependencies** to inspect GUI dependencies, **Paradox: Inspect Static GUI Layout** for calculated layout data, and **Paradox: Browse GUI Widget Palette** for available widgets and their preview data. **Paradox: Load Save Values for GUI Preview** accepts a supported save-file path to provide a value snapshot.

These tools report static data. They do not render the live CK3 interface, execute datafunctions in the game, or replace an in-game layout test. Ironman and binary saves are unsupported. For source changes, follow [Authoring and validation](Authoring-and-validation#edit-gui-source).

## Limits


- Provider guards remain upstream: rename is restricted to supported mod-owned script identifiers. GUI/localization initiation, inherited/vanilla identifiers and named graphics assets are not made renameable by this package.
- Formatting is the server's script document formatter. No range/on-type formatter, broad style controls, or equivalent GUI/localization formatter is added.
- No call/type hierarchy, implementation/declaration/type-definition provider, semantic selection ranges, document highlights, document-link provider, code lenses, file-rename reference updates, or general refactoring provider exists in the bootstrap server. Later server versions can add providers independently of this package.
- GUI layouts and save values are static data. There is no native JavaScript/canvas designer, live game renderer, debugger, event execution, or runtime scope inspection. Ironman/binary saves remain unsupported.
- Theme-banner/texture paths are navigable. This package does not add DDS conversion, a graphical dynasty/event canvas, a coat-of-arms editor, Workshop publishing, or an arbitrary color picker. DDS image hovers, including transparency, were checked in Sublime Text 4200 on Windows.
- Signature help, completion richness and localization resolution depend on the server's knowledge and the loaded game/mod context. Missing game/log paths reduce available information.
