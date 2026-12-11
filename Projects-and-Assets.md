A Division Engine project is a folder on disk. It holds a small JSON project file, one world file, and an `Assets` tree that the editor watches for changes. There is no pack/cook step: saving writes the project and world JSON, and assets are loaded on demand.

## Project folder

```
MyProject/
├── MyProject.divp              project settings and editor layout
├── MyProject.wld               current world (entities + components)
├── MyProject.sln               generated for script editing
├── MyProject.Player.csproj     generated, compiles Assets/**/*.cs
├── MyProject.Editor.csproj     generated, compiles Assets/**/Editor/**/*.cs
└── Assets/
    ├── Props.divmeta           folder metadata (asset GUIDs, import settings)
    ├── rock.png
    ├── ambience.ogg
    ├── Demo Library/           created by "add demo to project" (optional)
    │   └── monolith.dsdf
    └── Scripts/
        ├── Scripts.divmeta
        ├── PlayerController.cs
        └── Editor/
            └── CustomGizmo.cs
```

| File | Format | Contents |
| --- | --- | --- |
| `<name>.divp` | JSON | `DivisionProject`: name, version, last saved time, dock tree, floating group bounds and per-tab state (the Properties lock) |
| `<world>.wld` | JSON | `WorldData`: entity IDs, component type names and string-encoded field values |
| `<folder>.divmeta` | JSON | `FolderMetadata`: one `AssetMetadata` per file (GUID, relative path, type, size, modified time, tags, custom properties) |
| `.sln` / `.csproj` | MSBuild | IDE tooling only; the runtime compiler does not read them |

Asset GUIDs are UUIDv7 values (`Guid.CreateVersion7`), so they are stable across moves and renames inside the project; imported files get fresh GUIDs instead of reusing another project's metadata.

The world file name comes from the world's `Name`. Loading reads the first top-level `*.wld` in the project folder, and saving writes the current world under its own name. Only one world is active at a time.

Both project and world are written through a sibling temp file and an overwrite move, so an interrupted save cannot truncate the previous file. Saving is refused until the first script compile after project load succeeds, because the in-memory world may still be missing script-defined components; a failed compile keeps that block in place, and the warning asks for the scripts to be fixed and compiled again before saving.

## Creating, opening and saving

| Action | Behavior |
| --- | --- |
| **File → New** | Closes the open project and creates a new in-memory default world. Nothing is written until **Save As** |
| **File → Open** | Folder picker; the folder must contain a `.divp` |
| **File → Recent Projects** | Up to the configured maximum, with **Clear All** |
| **File → Save** | Writes the `.divp` and current `.wld`; captures the dock layout |
| **File → Save As** | Project name dialog plus folder picker, then writes the project, world and generated solution files |
| **Autosave** | Periodically calls Save while a project is loaded and play mode is off, and once more on editor exit; the interval is counted in editor updates |

The editor settings file remembers the recent-project list. Project loading also triggers asset database initialization, file watching, script compilation and renderer rebinding.

## Assets

Every file under `Assets` is an asset with a stable GUID. Files enter a project in three ways: dropping them on the Assets window (or on one of its folder cards/rows) from Explorer, a browser or another application; **Import .dsdf model…** in the background context menu or the cube button in the toolbar, which validates a model before copying it; and writing or copying a file into `Assets` directly, which the file watcher picks up. There is no general import dialog.

External drops and the `.dsdf` importer follow the same rules:

- Only paths inside the project's `Assets` folder are accepted.
- Nothing is overwritten: a colliding name gets a Windows-style ` (1)` suffix before the extension, counting up.
- `.divmeta` files are skipped, so imported files receive new GUIDs from this project instead of reusing another project's metadata.
- Folders are copied recursively, skipping junctions/reparse points, and a folder cannot be copied into itself.
- An image dragged from a browser as a bitmap with no backing file is saved as `imported-image.png`.
- The destination tree is rescanned before the drop handler returns, so every new file has metadata immediately.

`AssetDatabase` owns the metadata:

- `AllAssetsByID` maps GUID to `AssetMetadata`.
- `Folders` maps relative folder path to `FolderMetadata`.
- `.divmeta` files are hidden from the asset list and written when metadata changes.
- Renaming or moving a file inside `Assets` adopts the removed asset's metadata when the file size and timestamp match (with a size-only fallback when exactly one orphan matches), so existing `AssetRef` GUIDs keep working.
- `MoveAsset` rewrites both folder metadata files in the same operation and `RenameAsset` rewrites the containing folder's, so neither needs a watcher round-trip; `CanMoveAsset` is the non-destructive check the drag preview uses.
- `RenameAsset` refuses to change a file extension, because that would silently change the asset type; a case-only rename is routed through a temporary name so it works on Windows.
- `RenameFolder` remaps every asset path below the renamed folder and keeps each GUID.
- `RefreshFolderTree` scans a folder and everything below it; `IsAssetFolderPath` gates every import and move destination.
- Events: `AssetsUpdated` wakes the texture system and the script pipeline (which also listens to `FolderChanged`); the Assets window also listens for `AssetMoved` and `AssetRenamed`.

`AssetManager` loads and caches the runtime objects:

```csharp
Asset? any = ProjectManager.AssetManager?.Get(id);
TextureAsset? texture = ProjectManager.AssetManager?.Get<TextureAsset>(id);
TextureAsset? loaded = await ProjectManager.AssetManager!.LoadAssetAsync<TextureAsset>(id);
```

Loads are idempotent and type-checked against the metadata. `UnloadAsset`, `InvalidateAsset` and `UnloadAll` control the cache; `AssetLoadStateChanged` reports `Unloaded`, `Loading` and `Loaded` states to the UI. Only Texture, Material, Script, SDF and Audio have asset classes, so a load request for a Font or Shader asset returns null: those types are listed and classified, not loaded.

### Asset types

| Type | Extensions | Current loader |
| --- | --- | --- |
| Texture | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tga` | Import settings and metadata only; pixels are decoded by SkiaSharp on demand (`GetPixelData`), mip-chained and packed into the GPU texture buffer by `TextureSystem` |
| Script | `.cs` | Source text compiled by the Roslyn pipeline |
| Audio | `.wav`, `.ogg` | Decoded to an interleaved float clip; `.mp3` is classified as audio, but this build has no MP3 decoder |
| SDF | `.obj`, `.fbx`, `.gltf`, `.sdf`, `.sdflib` | Stored as raw model bytes; scene geometry is authored with SDF components, not imported meshes |
| SDF | `.dsdf` | Parsed and validated into a `DsdfDocument` (see below) |
| Material | `.mat` | Parsed as JSON |
| Font | `.ttf`, `.otf` | Recognised and listed; no font loader is installed in this build |
| Shader | `.shader`, `.hlsl` | Recognised and listed; compute shaders are written as C# `[Shader]` structs |

Classification is purely by file extension (`AssetDatabase.DetermineAssetType`). Unknown extensions appear as plain files and do not get an asset type. HLSL sources are their own type rather than scripts, so dropping one into the project can never break script compilation.

### DSDF models

`.dsdf` files are SDF assets. `SDFAsset.LoadAsync` reads the bytes, and for a `.dsdf` file also runs `DsdfReader.Read`: the parsed document is exposed as `SDFAsset.Document` and any reader warnings as `DocumentWarnings`. A document that fails validation is reported as an invalid DSDF asset (the reader raises `DsdfFormatException`), the asset stays unloaded, and the rest of the project is unaffected.

DSDF models are usable in the editor without importing them into a project:

- Double-clicking a `.dsdf` asset opens it in the [Geometry Editor](Geometry-Editor); **Open in Geometry Editor** is also in its context menu.
- `.dsdf` tiles and Demo Library cards get a rendered preview thumbnail (`DsdfThumbnailRenderer`), cached in memory (64 entries) so scrolling does not re-render.
- The **Demo Library** page and the `.dsdf` importer copy models into a project as ordinary assets; see below.

Once a model is a project asset it is still just bytes for the runtime: nothing in this build instantiates an `SDFAsset.Document` as scene geometry.

### Texture import settings

Selecting a texture in the Assets window shows its import settings, stored in that asset's metadata:

| Setting | Values | Default |
| --- | --- | --- |
| Sampling | Point, Bilinear | Bilinear |
| Texture Type | Texture2D, Texture3D, Cubemap | Texture2D |
| Cubemap Layout | None, Equirectangular, Cross, VerticalCross | None |
| Max Mipmap | 0–16 | 12 |

Changing a setting invalidates the loaded asset and marks the texture buffer dirty, so the viewport rebuilds the buffer. Cubemaps are forced to a single mip level. The SDF shaders currently filter bilinearly regardless of the Sampling setting; see [Materials and Textures](Materials-and-Textures). **Edit → Reload Textures** rebuilds everything from disk.

## Assets window

The window has two pages on a rail down its left edge: **Assets** and **Demo Library**. The Assets page is a project browser with two views (tiles or table), a type filter, an editable path box, an up-one-level button, a `.dsdf` import button and an item count.

- The filter selects All Assets, Textures, Models/SDF, Materials, Scripts, Audio or Fonts. There is no Shader filter.
- Tiles show texture thumbnails, rendered previews for `.dsdf` models and load-state tinting (green loaded, blue loading, red unloaded). Scripts carry a `PLAYER` or `EDITOR` badge based on whether their path contains an `Editor` folder.
- The table view has Name, Type and Size columns; script rows show a small `P` or `E` badge instead of the full label, and folder sizes are filled in asynchronously.
- An empty-state overlay appears when the folder has no items.

Double-click behavior:

- Folder: navigate into it. The folder context menu's **Open** uses Explorer instead.
- Script: open the generated Visual Studio solution at that file.
- `.dsdf` asset: open in the [Geometry Editor](Geometry-Editor).
- Anything else: open with the system default application.

Clicking the name of an already-selected item again after a deliberate pause (between 1.2 s and 3.5 s) starts an in-place rename, Windows Explorer style. A normal double-click still navigates or opens.

Context menus:

| Target | Actions |
| --- | --- |
| Background | Import .dsdf model…, Show in Explorer, New Folder, New Component, New System, New Singleton, New Script, New Compute Shader, New Post Process Shader, New Post Process Effect, New Text File, New JSON File |
| Folder | Open (Explorer), Rename, Delete |
| File | Open, Rename, Copy Path, Delete |
| Asset | Open, Open in Geometry Editor (`.dsdf` only), Show in Explorer, Copy GUID, Copy Path, Rename, Delete |

The template entries create files from the built-in templates described in [Scripting](Scripting); the two post-process entries are the shader + component pair described in [Custom Post-Process Effects](Custom-Post-Process-Effects). They are normal assets and compile on the next pass. **Import .dsdf model…** and the toolbar button open a multi-select picker filtered to `*.dsdf` and import into the folder currently shown.

Deleting an asset or folder asks for confirmation, then deletes it permanently; it is not undoable. Renaming an entity or an asset is also outside the undo stack.

### Drag and drop

Asset tiles and table rows are drag sources and drop targets:

- Dragging an asset onto a folder card or folder row moves the file, preserving its GUID and import settings. The preview uses `AssetDatabase.CanMoveAsset`, so a conflict or a destination outside `Assets` is rejected before anything changes, and a drop on the folder the asset already lives in is a no-op.
- Dragging an asset onto an `AssetRef` field in the Properties window assigns it when the types are compatible; an untyped `AssetRef` accepts any asset.
- Dragging out to Explorer hands over a staged copy under the project's `.division-drag` folder (a hard link where possible), so Explorer can copy or move the item without touching the project file, and folder exports omit `.divmeta`.
- Dropping files, folders or an image from outside the editor imports into the folder being viewed, or into the folder card or row under the pointer. The import rules are listed above.
- Dropping a texture on an object in the Environment window's viewport assigns it to the material picked from the object ID buffer at that pixel: an `SDFTerrainMaterial` takes its ground albedo map, an `SDFMaterial` takes `albedoMap`, and the terrain material wins when both exist. The assignment goes through the same path as a Properties edit, so it is undoable. [Materials and Textures](Materials-and-Textures) covers the material side; `--cli environmentdroptest` covers the lookup and undo.

## Demo Library

The Demo Library page is a built-in browser for DSDF sample models. The library is a `DemoLibrary` folder beside the editor executable rather than part of a project, so the page works before a project is opened; `DIVISION_DEMO_LIBRARY_PATH` points it at another folder. The repository ships ten models; every file is parsed and validated when the page is first shown, and a broken model is reported once and skipped instead of taking the page down.

Each card shows the model name, up to two tags, its node count and a rendered 124×104 thumbnail. The search box filters by name, description and tag text. Double-clicking a card opens the file in the [Geometry Editor](Geometry-Editor); **Copy Path** and **Show in Explorer** are in the card's context menu.

**Import to Project** (the card's Import button or the context menu) copies the model into the project's `Assets/Demo Library` folder, creating the folder when needed. It uses the same validating importer as the file picker, so it refuses a broken document, never overwrites an existing file (it adds a numbered suffix) and refreshes the asset database before returning. The action is disabled while no project is open.

## Script solution

`ProjectScaffolder` writes the `.sln`, `.Player.csproj` and `.Editor.csproj` files whenever a project is created, loaded or saved. They reference the installed engine assembly and every assembly the editor has loaded, so IntelliSense and debugging work in Visual Studio. They deliberately do not compile the scripts for the engine: runtime compilation is done by Roslyn from the source text, and the generated files are only for IDE support.

The player project compiles `Assets/**/*.cs` and excludes any `Editor` folder. The editor project compiles only `Assets/**/Editor/**/*.cs` and references the player project.

## Asset references

Components never store paths. They store `AssetRef<T>` values, which contain the asset GUID and expected type:

```csharp
public AssetRef<TextureAsset> albedoMap = default;
public AssetRef<AudioAsset> clip = default;
```

The Properties window renders an asset picker for these fields. `AssetRef<T>.LoadedAsset` resolves through the current `AssetManager`; an unresolved reference simply reports `IsLoaded == false` and is skipped by the renderer or audio system.

## Command line checks

The asset, demo and geometry paths are covered by headless commands. Each builds whatever temporary project or world it needs, so none requires an open editor project.

| Command | Checks |
| --- | --- |
| `assettest` | 24 checks: drag payloads, field-type compatibility, export staging, import naming, GUID and import-settings preservation across moves, folder path remapping, conflicts, moves outside `Assets`, cached instances, and metadata after a project reopen |
| `demotest` | Demo Library validation, graph round-trip and thumbnails, written under `artifacts/dsdf-demo` |
| `geometrytest` | DSDF format/operator coverage and Geometry Editor round-trip |
| `environmentdroptest` | Environment-window texture drop: target resolution, terrain-material preference, object-ID picking and undo |
| `scripttest` | Script manifest, player/editor compilation and world reload end to end |

See [Division CLI](Division-CLI) for the full command and option list, [Projects and Scripting API](Projects-and-Scripting-API) for the project, asset and compiler types, and [Materials and Textures](Materials-and-Textures) for how texture assets reach the shader.
