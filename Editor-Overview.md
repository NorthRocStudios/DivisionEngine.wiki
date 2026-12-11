The editor is an Avalonia application that hosts the renderer in an embedded viewport and drives the ECS on the UI thread. This page covers the shell, the windows and the day-to-day workflow; [Dockable Editor Windows](Dockable-Editor-Windows) covers the layout system, [Editor Layouts](Editor-Layouts) covers presets and locked inspectors, and [Editor Styles](Editor-Styles) covers the visual style sheets.

## Main window

The window is built from three strips:

- **Menu bar and toolbar** at the top.
- **Dock host** in the centre, holding every editor panel as tabs in a tree of splits.
- **Status strip** at the bottom: recent control feedback, a progress bar fed by editor tasks, and a task counter. Clicking the progress area opens a flyout listing each background task; individual tasks can be dismissed and completed tasks cleared.

The toolbar contains:

| Control | Action |
| --- | --- |
| Play / Stop | `EngineCore.EnterPlayMode()` / `ExitPlayMode()`; the icon changes with state |
| Pause / Resume | `EngineCore.Pause()` / `Resume()` while in play mode |
| Advance Frame | Enabled while paused; runs exactly one `Update` + `FixedUpdate` step |
| Mode label | `Editing`, `Playing` or `Paused` |
| Voxel SDF (Preview) | Live toggle between the exact SDF path and the voxel clipmap; tinted green when the voxel path is on |

## Menus

| Menu | Items |
| --- | --- |
| **File** | New, Open, Recent Projects (with Clear All), Save, Save As, Exit. Disabled entirely during play mode |
| **Edit** | Undo, Redo, Reload Textures, Reload All Shaders, Recompile Scripts, Clear Shader Cache and Recompile |
| **Add** | Empty Entity, Empty Transform, Camera, Environment, Directional Light, Point Light, Area Light, Sphere, Box, Rounded Box, Donut, Pyramid, Plane, Cylinder, Capsule, Cone, Terrain |
| **Layouts** | Default, Focus Editor, Focus Assets, Wide Viewport, Minimal, Debug, then Custom Layouts, Save Current Layout..., Delete Custom Layout |
| **View** | Every catalog window (World, Environment, Assets, Console, Properties, Settings, Developer, Systems, Geometry Editor), plus an Examples submenu holding Node Editor (Example) |
| **Logs** | Open Log Directory, Open Current Log File |
| **Help** | About (opens this wiki), Roadmap (Trello), Forum (GitHub Discussions), Check Out Our Website! |

The **Add** menu and the World window's background menu create entities through `DefaultEntities`; every creation is undoable and selects the new entity. **Layouts** is disabled until a project is open, because the current layout is stored in the project file. Audio Source and Audio Listener presets exist only in the World window's **Audio** submenu.

## Windows

| Window | What it does | Default zone |
| --- | --- | --- |
| **World** | Flat entity list with search, rename, duplicate, delete, an enabled toggle and the create menu | Left |
| **Environment** | Embedded render viewport, debug view, icons/bounds/grid toggles, camera reset, resolution/FPS readout | Centre |
| **Properties** | Inspector for the selected entity, asset, or the world; supports lock and multiple instances | Right |
| **Settings** | Editor, engine and input settings | Right |
| **Assets** | Project asset browser, demo library and file creation | Bottom |
| **Console** | Log viewer with terminal and verbose views, filters and a command bar | Bottom |
| **Developer** | Color palette and Material Icons reference with search | Bottom |
| **Systems** | Live system list with priorities, callback counts, timings and errors | Bottom |
| **Geometry Editor** | Geometry-nodes workspace with DSDF import/export and a shape preview | Centre |
| **Node Editor (Example)** | Demonstrator for the shared node-graph toolkit | Centre (Examples only) |

Open a window from **View**, from the **+** button on any tab group, or let it restore from the saved layout. Opening a window that is already present focuses its tab instead of creating a duplicate; **Duplicate Tab** deliberately creates a second instance. **View > Properties** is the exception: it always opens a new inspector so several can be locked to different objects.

### World

The World window lists every entity except the hidden editor camera. Each row shows the entity ID and its `Name`; the search box filters by either. Rows for entities that own an `Enabled` component have an eye button that switches the entity on or off without deleting it, and dim the name while it is off. Right-click a row for **Rename**, **Duplicate** and **Delete**, or right-click empty space for the create menu, grouped into Lights, Scene (Camera, Environment), SDF Primitives (including Terrain), SDF Fractals and Audio. Deleting an entity through this window is undoable.

### Environment

The Environment window hosts the live viewport. Its toolbar has:

- **Debug Mode** - shaded, depth, world normals, object ID, ray steps, shadows, BRDF, specular, diffuse or mip cascades.
- **Icons**, **Bounds** and **Grid** toggles; the grid also has a plane selector (XZ, XY, YZ).
- **Reset camera** - levels the editor camera by restoring its default rotation while keeping its position.
- A width/height/FPS readout.

More than one Environment window can be opened; they share the renderer's embedded surface. Dragging a texture asset from the Assets window onto an object in the viewport assigns it to that object's material; a highlight shows the pick while dragging. See [Materials and Textures](Materials-and-Textures).

### Properties

The Properties window is selection-driven:

- Selecting an entity shows a card per component, with remove buttons and an **Add Component** flyout. The flyout lists every concrete `IComponent` type found in the loaded assemblies, with search. Custom post-process effect components are deliberately hidden there: they are added and ordered inside the camera's `PostProcessing` card.
- The header has an enabled checkbox for entities that own `Enabled`, and a **lock** button that pins the window to the current object like Unity's Inspector.
- Selecting an asset shows its metadata: dimensions, mip levels, load state, type, size, GUID, path, last modified, plus texture import settings or script diagnostics.
- Selecting nothing shows **World Stats**, **Environment** and **Rendering** tabs. The Rendering tab reports live texture, SDF object and light counts.

Fields are rendered from their types and attributes; see [Components API](Components-API) for the supported types. Each field has a context menu with **Reset to Default**, and asset fields also offer **Open Asset**. Inspector edits are undoable.

A locked Properties window keeps showing and editing its target while the editor selection moves on. The lock and its target are part of the editor layout, so they survive project saves. See [Editor Layouts](Editor-Layouts).

### Console

The Console shows the engine log with:

- Severity filter, text search and optional grouping of repeated messages.
- A maximum of 1,000 displayed entries; clearing the log preserves script diagnostics.
- Two views: **Terminal** (compact monospace lines plus the command bar) and **Verbose** (cards with caller info and expandable multi-line messages).
- A command bar with up/down history, a searchable command reference (**help**), and a stop button while a child CLI command runs.

The console handles editor-local commands itself (`help`, `clear`, `recompile`, `filter`, `search`, `count`, `diagnostics`, `view`, `collapse`, `autoscroll`, `log`, `open`, `dir`, `exit`, `cancel`, `cd`, `pwd`, `play`, `save`, `reload-shaders`, `world`, `entities`, `layout`). Anything else is looked up in the Division CLI catalog and run as a child process; its output streams back into the console.

### Developer

The Developer window is a reference tool with two tabs:

- **Colors** - every `ColorPalette` entry with its name and value, searchable.
- **Material Icons** - every icon kind, searchable, with a size selector. Cards are built lazily in batches because there are thousands of glyphs.

It is useful when writing `[NodeMenuItem(..., Icon = "...")]` or picking palette values for components.

### Systems

The Systems window lists every system in the current world, sorted by priority. Each row shows the class, assembly, priority badge, one chip per overridden callback with its live call count, and the last duration. A system that throws gets an error badge and its message; systems that failed to load are listed from `World.SystemLoadErrors`. The header also reports script compilation status. See [ECS and Components](ECS-and-Components).

### Settings

The Settings window has three sections:

- **Editor**: Auto Save, Auto Save Interval (frames), Max Recent Projects, Editor Handle Scale, Cache Compiled Shaders, Precompile Shaders In Background, Optimize SDF Shader In Background.
- **Engine**: resolution width/height, fullscreen, VSync, checkerboard rendering, Voxel SDF rendering, voxel grid resolution, voxel update budget, Max FPS, Auto Recompile On Script Change, Reload World On Recompile.
- **Input**: mouse sensitivity. Key bindings are fixed in this build.

## Play mode

Play mode runs the same `EngineCore` that the player uses, without leaving the editor:

1. **Play** clones the current world into a backup (`EngineCore.SaveWorldState`), starts the engine (which calls `Awake`), and raises `PlayModeChanged`.
2. `EditorCameraSystem` deactivates the editor camera and reactivates gameplay cameras while playing. Pausing re-activates the editor camera so the scene can be inspected.
3. **Pause** stops `RunFrame` from stepping; **Advance Frame** calls `RunFrame(step: true)` once.
4. **Stop** stops the engine, restores the pre-play world in place and clears undo history and selection, because every component instance was replaced.

The File menu is disabled during play. Gizmos remain usable, but transform edits made during play are discarded when the world is restored.

## Editor camera, selection and gizmos

- **Move**: WASD or arrow keys; Q/E or Page Down/Page Up for down/up.
- **Sprint**: Shift.
- **Look**: right-mouse drag; only while the 3D viewport has focus.
- **Speed**: mouse wheel scales `EditorCamera.movementSpeed` by 5% per notch.
- **Level view**: the Environment window's reset-camera button restores the default rotation.

Click an object in the Environment window to select it. Picking reads the renderer's per-pixel object ID buffer; icons are tested first, then gizmo handles, then scene objects. Clicking empty space clears the selection and shows world properties.

Selecting an entity shows a transform gizmo:

- Handles **1–3** translate along X/Y/Z.
- Handles **5–7** scale along X/Y/Z.
- Handles **8–10** rotate around X/Y/Z.

A full drag becomes one `TransformCommand` in the undo history.

## Undo and redo

`UndoManager` keeps up to 100 commands. Rapid successive edits of the same field merge into one entry. These actions are undoable:

- Entity creation, duplication and deletion.
- Component add and remove.
- A complete gizmo drag.
- Inspector field edits, including the enabled toggle.

Not undoable: entity rename, asset creation/rename/delete, layout changes and node-graph edits (the node editor has its own history). Undo history is cleared when a project loads, when a new project is created, and when play mode stops.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+S` | Save project |
| `Ctrl+D` | Duplicate selected entity |
| `Delete` | Delete selected entity |
| `Enter` / `Esc` | Commit / cancel inline rename |

Node canvas and Geometry Editor shortcuts are listed on [Node Editor](Node-Editor) and [Geometry Editor](Geometry-Editor).

## Autosave and project state

When Auto Save is on and a project is loaded, `AutosaveProjectSystem` saves outside play mode: the interval is counted in editor frames (the first save waits about 120 frames), and another save runs on application exit when play mode is off. The dock tree and floating-window bounds are captured with the project on manual saves, project close and window close; autosave only writes the project and world data.

See [Projects and Assets](Projects-and-Assets) for the project format, and [Engine Architecture](Engine-Architecture) for the editor/player loop differences.
