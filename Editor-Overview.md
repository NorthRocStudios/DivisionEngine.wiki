The editor is an Avalonia application that hosts the renderer in an embedded viewport and drives the ECS on the UI thread. This page covers the shell, the windows and the day-to-day workflow; [Dockable Editor Windows](Dockable-Editor-Windows) covers the layout system in detail.

## Main window

The window is built from three horizontal strips:

- **Menu bar and toolbar** at the top.
- **Dock host** in the centre, holding every editor panel as tabs in a tree of splits.
- **Status strip** at the bottom: recent control feedback, a progress bar fed by editor tasks, and a task counter.

The toolbar contains:

| Control | Action |
| --- | --- |
| Play / Stop | `EngineCore.EnterPlayMode()` / `ExitPlayMode()`; the icon changes with state |
| Pause / Resume | Freezes or resumes simulation while staying in play mode |
| Advance Frame | Enabled while paused; runs exactly one `Update` + `FixedUpdate` step |
| Mode label | `Editing`, `Playing` or `Paused` |
| Voxel SDF | Live toggle between the exact SDF and the voxel clipmap path |

## Menus

| Menu | Items |
| --- | --- |
| **File** | New, Open, Recent Projects (with Clear All), Save, Save As, Exit |
| **Edit** | Undo, Redo, Reload Textures, Reload All Shaders |
| **Add** | Empty Entity, Empty Transform, Camera, Environment, Directional/Point/Area Light, Sphere, Box, Rounded Box, Donut, Pyramid, Plane, Cylinder, Capsule, Cone, Terrain |
| **Layouts** | Default, Focus Editor, Focus Assets, Wide Viewport, Minimal, Debug |
| **View** | Every catalog window, plus an Examples submenu |
| **Logs** | Open Log Directory, Open Current Log File |
| **Help** | About, Roadmap, Forum, website link |

The **Add** menu and the World window's background menu create the same presets through `DefaultEntities`; every creation is undoable and selects the new entity. **Layouts** is disabled until a project is open, because layouts are stored in the project file.

## Windows

| Window | What it does | Default zone |
| --- | --- | --- |
| **World** | Flat entity list with search, rename, duplicate, delete and the create menu | Left |
| **Environment** | Embedded render viewport, debug-mode selector, icon toggle, resolution/FPS readout | Centre |
| **Properties** | Inspector for the selected entity, asset, or the world itself | Right |
| **Settings** | Editor, engine and input settings | Right |
| **Assets** | Project asset browser and file creation | Bottom |
| **Console** | Filterable log viewer and command bar | Bottom |
| **Developer** | Color palette and Material Icons reference with search | Bottom |
| **SDF Playground** | Example node graph (flagged as an example in the View menu) | Centre only |

Open a window from **View**, from the **+** button on any tab group, or let it restore from the saved layout. Opening a window that is already present focuses its tab instead of creating a duplicate; **Duplicate Tab** deliberately creates a second instance.

### World

The World window lists every entity except the hidden editor camera. Each row shows the entity ID and its `Name`; the search box filters by either. Right-click a row for **Rename**, **Duplicate** and **Delete**, or right-click empty space for the create menu, grouped into Lights, Scene, SDF Primitives, SDF Fractals and Audio. Deleting an entity through this window is undoable.

### Environment

The Environment window hosts the live viewport. Its header reports the embedded resolution and FPS. The **Debug Mode** dropdown switches the renderer's debug view (shaded, depth, normals, object IDs, ray steps, shadows, BRDF parts, mip levels). **Show Icons** toggles the camera/light/speaker icons drawn in the viewport. More than one Environment window can be opened; they share the renderer's embedded surface.

### Properties

The Properties window is selection-driven:

- Selecting an entity shows a card per component, with remove buttons and an **Add Component** flyout. The flyout lists every concrete `IComponent` type found in the loaded assemblies, with search.
- Selecting an asset shows its metadata: dimensions, mip levels, load state, type, size, GUID, path, last modified, plus texture import settings or script diagnostics.
- Selecting nothing shows world tabs: world stats, environment/lighting cards and renderer information.

Fields are rendered from their types and attributes; see [Components API](Components-API) for the supported types. Each field has a context menu with **Reset to Default**, and asset fields also offer **Open Asset**. Inspector edits are undoable.

### Console

The Console shows the engine log with:

- Severity filter and text search.
- Grouping of repeated messages.
- A maximum of 1,000 displayed entries.
- A command bar for editor commands and script building; up/down recall history, Enter runs, Esc clears.

Script compilation diagnostics are preserved when the log is cleared.

### Developer

The Developer window is a reference tool with two tabs:

- **Colors** - every `ColorPalette` entry with its name and value, searchable.
- **Material Icons** - every icon kind, searchable, with a size selector.

It is useful when writing `[NodeMenuItem(..., Icon = "...")]` or picking palette values for components.

### Settings

The Settings window has three sections:

- **Editor**: Auto Save, Auto Save Interval (frames), Max Recent Projects, Editor Handle Scale, Cache Compiled Shaders, Precompile Shaders In Background.
- **Engine**: resolution, fullscreen, VSync, checkerboard rendering, voxel SDF and its resolution/budget, Max FPS, Auto Recompile On Script Change, Reload World On Recompile.
- **Input**: mouse sensitivity. Key bindings are fixed in this build.

## Play mode

Play mode runs the same `EngineCore` that the player uses, without leaving the editor:

1. **Play** clones the current world into a backup (`EngineCore.SaveWorldState`), starts the engine, and raises `PlayModeChanged`.
2. The editor camera is deactivated and gameplay cameras are reactivated by `EditorCameraSystem`.
3. **Pause** stops `RunFrame` from stepping; **Advance Frame** calls `RunFrame(step: true)` once.
4. **Stop** stops the engine, restores the pre-play world in place and clears undo history and selection, because every component instance was replaced.

The File menu is disabled during play. Gizmos remain usable, but transform edits made during play are discarded when the world is restored.

## Editor camera, selection and gizmos

- **Move**: WASD or arrow keys; Q/E or Page Down/Page Up for down/up.
- **Sprint**: Shift.
- **Look**: right-mouse drag.
- **Speed**: mouse wheel adjusts `EditorCamera.movementSpeed`.

Click an object in the Environment window to select it. Picking reads the renderer's per-pixel object ID buffer; clicking a gizmo handle takes priority over object selection. Clicking empty space clears the selection and shows world properties.

Selecting an entity shows a transform gizmo:

- Handles **1–3** translate along X/Y/Z.
- Handles **5–7** scale along X/Y/Z.
- Handles **8–10** rotate around X/Y/Z.

A full drag becomes one `TransformCommand` in the undo history.

## Undo and redo

`UndoManager` keeps up to 100 commands. These actions are undoable:

- Entity creation, duplication and deletion.
- Component add and remove.
- A complete gizmo drag.
- Inspector field edits.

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

Node canvas shortcuts are listed on [Node Editor](Node-Editor).

## Autosave and project state

When Auto Save is on and a project is loaded, the editor periodically calls `ProjectManager.SaveCurrentProject()` outside play mode, and again on application exit. The dock tree and floating-window bounds are written with the project on manual saves, project close and window close.

See [Projects and Assets](Projects-and-Assets) for the project format, and [Engine Architecture](Engine-Architecture) for the editor/player loop differences.
