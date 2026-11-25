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
    └── Scripts/
        ├── Scripts.divmeta
        ├── PlayerController.cs
        └── Editor/
            └── CustomGizmo.cs
```

| File | Format | Contents |
| --- | --- | --- |
| `<name>.divp` | JSON | `DivisionProject`: name, version, last saved time, dock layout and floating group bounds |
| `<world>.wld` | JSON | `WorldData`: entity IDs, component type names and string-encoded field values |
| `<folder>.divmeta` | JSON | `FolderMetadata`: one `AssetMetadata` per file (GUID, relative path, type, size, modified time, tags, custom properties) |
| `.sln` / `.csproj` | MSBuild | IDE tooling only; the runtime compiler does not read them |

The world file name comes from the world's `Name`. Loading reads the first top-level `*.wld` in the project folder, and saving writes the current world under its own name. Only one world is active at a time.

Both project and world are written through a temp file and an overwrite move, so an interrupted save cannot truncate the previous file. Saving is refused while the first script compile is still pending, because that world may be missing script-defined components.

## Creating, opening and saving

| Action | Behavior |
| --- | --- |
| **File → New** | Closes the open project and creates a new in-memory default world. Nothing is written until **Save As** |
| **File → Open** | Folder picker; the folder must contain a `.divp` |
| **File → Recent Projects** | Up to the configured maximum, with **Clear All** |
| **File → Save** | Writes the `.divp` and current `.wld`; captures the dock layout |
| **File → Save As** | Project name dialog plus folder picker, then writes the project, world and generated solution files |
| **Autosave** | Periodically calls Save when a project is loaded and play mode is off |

The editor settings file remembers the recent-project list. Project loading also triggers asset database initialization, file watching, script compilation and renderer rebinding.

## Assets

Every file under `Assets` is an asset with a stable GUID. Copying a file into the folder is the import step: the file watcher notices it, refreshes the folder metadata and the asset appears in the Assets window. There is no import dialog and no drag-and-drop into the window.

`AssetDatabase` owns the metadata:

- `AllAssetsByID` maps GUID to `AssetMetadata`.
- `Folders` maps relative folder path to `FolderMetadata`.
- `.divmeta` files are hidden from the asset list and written when metadata changes.
- Renaming or moving a file inside `Assets` adopts the removed asset's metadata when the file size and timestamp match, so existing `AssetRef` GUIDs keep working.
- Events `FolderChanged` and `AssetsUpdated` feed the Assets window, script pipeline and texture system.

`AssetManager` loads and caches the runtime objects:

```csharp
Asset? any = ProjectManager.AssetManager?.Get(id);
TextureAsset? texture = ProjectManager.AssetManager?.Get<TextureAsset>(id);
TextureAsset? loaded = await ProjectManager.AssetManager!.LoadAssetAsync<TextureAsset>(id);
```

Loads are idempotent and type-checked against the metadata. `UnloadAsset`, `InvalidateAsset` and `UnloadAll` control the cache; `AssetLoadStateChanged` reports `Unloaded`, `Loading` and `Loaded` states to the UI.

### Asset types

| Type | Extensions | Current loader |
| --- | --- | --- |
| Texture | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tga` | Decoded by SkiaSharp into RGBA pixels, mipmapped and packed into the GPU texture buffer |
| Script | `.cs` | Source text compiled by the Roslyn pipeline |
| Audio | `.wav`, `.ogg` | Decoded to a float clip; `.mp3` is recognised as audio, but this build has no MP3 decoder |
| SDF | `.obj`, `.fbx`, `.gltf`, `.sdf`, `.sdflib` | Stored as raw model bytes; scene geometry is authored with SDF components, not imported meshes |
| Material | `.mat` | Parsed as JSON |
| Font | `.ttf`, `.otf` | Recognised and listed; no font loader is installed in this build |
| Shader | `.shader`, `.hlsl` | Recognised and listed; compute shaders are written as C# `[Shader]` structs |

Unknown extensions appear as plain files and do not get an asset type.

### Texture import settings

Selecting a texture in the Assets window shows its import settings, stored in that asset's metadata:

| Setting | Values | Default |
| --- | --- | --- |
| Sampling | Point, Bilinear | Bilinear |
| Texture Type | Texture2D, Texture3D, Cubemap | Texture2D |
| Cubemap Layout | None, Equirectangular, Cross, VerticalCross | None |
| Max Mipmap | 0–16 | 12 |

Changing a setting invalidates the loaded asset and marks the texture buffer dirty, so the viewport rebuilds with the new sampling. Cubemaps are forced to a single mip level. **Edit → Reload Textures** rebuilds everything from disk.

## Assets window

The Assets window is a project browser with two views (tiles or list), a type filter, an editable path box, an up-one-level button and an item count. Tiles show texture thumbnails and load-state tinting; scripts carry a `PLAYER` or `EDITOR` badge based on whether their path contains an `Editor` folder.

Double-click behavior:

- Folder: navigate into it.
- Script: open the generated Visual Studio solution at that file.
- Anything else: open with the system default application.

Context menus:

| Target | Actions |
| --- | --- |
| Background | Show in Explorer, New Folder, New Component, New System, New Singleton, New Script, New Compute Shader, New Text File, New JSON File |
| Folder / file | Open, Rename, Copy Path, Delete |
| Asset | Open, Show in Explorer, Copy GUID, Copy Path, Rename, Delete |

The **New Component**, **New System**, **New Singleton** and **New Compute Shader** entries create files from the built-in templates described in [Scripting](Scripting). They are normal assets and compile on the next pass.

Deleting an asset is permanent and not undoable. Renaming an entity or an asset is also outside the undo stack.

## Script solution

`ProjectScaffolder` writes the `.sln`, `.Player.csproj` and `.Editor.csproj` files whenever a project is created or loaded. They reference the installed engine assembly and every assembly the editor has loaded, so IntelliSense and debugging work in Visual Studio. They deliberately do not compile the scripts for the engine: runtime compilation is done by Roslyn from the source text, and the generated files are only for IDE support.

The player project compiles `Assets/**/*.cs` and excludes any `Editor` folder. The editor project compiles only `Assets/**/Editor/**/*.cs` and references the player project.

## Asset references

Components never store paths. They store `AssetRef<T>` values, which contain the asset GUID and expected type:

```csharp
public AssetRef<TextureAsset> albedoMap = default;
public AssetRef<AudioAsset> clip = default;
```

The Properties window renders an asset picker for these fields. `AssetRef<T>.LoadedAsset` resolves through the current `AssetManager`; an unresolved reference simply reports `IsLoaded == false` and is skipped by the renderer or audio system.

See [Projects and Scripting API](Projects-and-Scripting-API) for the project, asset and compiler types, and [Materials and Textures](Materials-and-Textures) for how texture assets reach the shader.
