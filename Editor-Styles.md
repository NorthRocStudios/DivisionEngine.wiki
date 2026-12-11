The editor's Avalonia styling lives in `DivisionEngine/Styles/`. Nothing else should declare a `<Style>`, and no C# file should hard-code an editor colour: styles own every look, and the C# that builds controls in code resolves the same tokens. This page is the styling reference for the panels described in [Editor Overview](Editor-Overview) and the graph windows described in [Node Editor](Node-Editor).

## Files

| File | Contains | When to add to it |
| --- | --- | --- |
| `Theme.axaml` | Design tokens: brushes, font sizes, corner radii | A new colour or metric the editor needs |
| `Base.axaml` | Element-level defaults for built-in controls (`GridSplitter`, `TabControl`, `TabItem`, `MenuItem`) | Every control of a type should change |
| `Components.axaml` | Opt-in looks selected with `Classes="..."` (buttons, field editors, popups, editor rows) | A look that more than one panel wants |
| `NodeEditor.axaml` | Node editor and graph tool styles | Graph tools |
| `Assets.axaml` | Assets panel header strip, file cards, inline create/rename card, script badges, empty state and asset table rows | Looks only the assets panel needs |
| `Console.axaml` | Console panel chrome, log rows, count badges and command bar | Looks only the console needs |
| `Properties.axaml` | Properties panel cards, section headers, field rows and editors, previews | Looks only the properties panel needs |
| `World.axaml` | World panel entity rows, inline rename box, header search and entity menus | Looks only the world panel needs |
| `Environment.axaml` | Environment panel's 25px render toolbar, its captions and overlay toggles | Looks only the environment panel needs |
| `MainWindow.axaml` | Main window shell: menu bar, play/pause toolbar, status bar, task flyout and dock chrome | Looks only the editor shell needs |
| `Settings.axaml` | Settings section headers and setting rows | Looks only the settings window needs |
| `Systems.axaml` | Systems header, compile and issue banners, system cards, callback chips and badges | Looks only the systems window needs |
| `Developer.axaml` | Developer window palette rows and icon grid | Looks only the developer window needs |
| `EditorStyles.axaml` | Merges `Theme.axaml` and loads every sheet above, in order | A new sheet file |

`App.axaml` includes only the third-party themes (Fluent, Material Icons and the Avalonia ColorPicker) and `EditorStyles.axaml`; the design tokens are merged inside `EditorStyles.axaml` rather than at application scope, so they share a resource layer with Fluent's own palettes instead of shadowing them.

## Load order and cascade

Sheets are listed in load order, and **load order is the cascade**: a later sheet refines an earlier one. `EditorStyles.axaml` puts `Base.axaml` first, then `Components.axaml`, then the graph and panel sheets. Within a sheet, general rules come before the pseudo-class rules that refine them (`:pointerover`, `:selected`, and so on). Avalonia ignores the order of class names on a control, so `Classes="a b"` and `Classes="b a"` are identical.

## Tokens

Every colour is a brush token declared in `Theme.axaml` and referenced with `{DynamicResource Div.Something}`. Rules:

- Keys are dotted and prefixed `Div.` so they can never collide with FluentTheme keys.
- Tokens live in a `ThemeDictionaries` entry keyed `Dark`. That is the only place Avalonia allows variant-specific values, and **theme dictionaries are only reachable through `DynamicResource`** - a `StaticResource` reference to one throws at runtime.
- `StaticResource` also cannot see tokens defined in a *sibling* style include, so use `DynamicResource` everywhere in the sheets.

Groups: `Div.Surface.*` (filled areas, darkest to lightest), `Div.Border.*`, `Div.Text.*`, `Div.Accent.*` (semantic non-neutral colours), `Div.Node.*` (graph vocabulary), `Div.FontSize.*`, `Div.Radius.*`.

### Adding a light theme later

Add a second dictionary to `Theme.axaml`:

```xml
<ResourceDictionary x:Key="Light">
  <SolidColorBrush x:Key="Div.Surface.Window" Color="#F3F3F3"/>
  <!-- ... -->
</ResourceDictionary>
```

No style has to change, because every style already goes through the token. Windows and controls pick the variant up from `RequestedThemeVariant` on `Application`.

## Adding a component look

1. Add a style keyed on a class, prefixed with the control kind: `<Style Selector="Button.my-tool">`.
2. Set only what differs from the built-in look; reference tokens for colour, type and radii.
3. Apply it with `Classes="my-tool"` in XAML, or `Classes = { "my-tool" }` in code.

If two control types share a look, list them in one selector (`Button.node-tool, ToggleButton.node-tool`). Note that a list selector resolves property names against the **common base type**, so a property that only exists on one of the types (for example `VerticalContentAlignment`) has to stay in its own style.

## Code-built UI

Much of the editor builds controls in C#. Two rules keep that consistent:

- Use `EditorPalette.Brush("Div.Some.Key", "#RRGGBB")` instead of a literal colour, and `EditorPalette.Metric("Div.Some.Key", fallback)` for numeric tokens such as a font size. The fallback keeps the look identical when no `Application` exists yet (headless commands) and makes a missing token a value that did not move rather than a crash.
- `NodeEditorTheme` is the graph's facade: its brushes resolve the `Div.Node.*` tokens, so the node look is themed from the same file as everything else. Port and category colours stay in that file because they are per-enum values, not chrome.

Prefer `Classes` over setting `Background`/`Foreground` inline: a local value beats every style, which is what makes inline styling impossible to retheme.

## Verifying a style change

`artifacts/styles-work/` holds a local harness (gitignored):

- `ab.ps1 -Mode baseline|after -Tag <name>` copies the baseline or migrated `App.axaml` and `NodeEditorWindow.axaml` into the editor, builds, and captures the editor at a fixed window rect. `-CaptureOnly` skips the build.
- `ui.ps1` drives the fixed-rect capture (and can click, hover and send keys), and `open-window.ps1 -MenuPath 'View','Geometry Editor'` opens a window through the View menu so a look can be checked against a window that is not in the startup layout.
- `diff_regions.py <before.png> <after.png>` compares two captures region by region, and `diff_console.py` does the same for console-only captures, where log timestamps legitimately change glyph pixels.

The 3D viewport, the FPS readout and the fade-out scrollbars are genuinely different frame to frame and are masked. Everything else must be pixel-identical. Captures record the OS accent colour, because the checked-toggle accent follows the Windows accent and a wallpaper slideshow can change it between runs - compare captures taken in the same accent state.

## Known follow-ups

- 43 colour literals remain in `NodeEditorTheme` (18 are the token fallbacks used when no application exists; the rest are the per-enum port and category palettes and their two neutral fallbacks), plus one each in `AssetsWindow.axaml.cs` and `MainWindow.axaml.cs`.
- The `tasks-foldout` class (main window) is applied in code but never styled; the console's `count-badge` class used to have the same problem and is now styled in `Console.axaml`.
- `NodeEditorTheme.GetPortBrush` and `GetCategoryBrush` palettes are still literals rather than tokens.
