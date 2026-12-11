This page covers the project, asset and script-compilation APIs. For the user-facing workflow, see [Projects and Assets](Projects-and-Assets) and [Scripting](Scripting).

## ProjectManager

`DivisionEngine.Projects.ProjectManager` is a static service.

| Member | Behavior |
| --- | --- |
| `CurrentProjectName` / `CurrentProjectPath` / `CurrentProjectData` | Open project state (all nullable) |
| `bool IsCurrentLoaded` | True when a project name and path are set |
| `AssetManager? AssetManager` | Asset cache for the open project |
| `event Action? ProjectLoaded` / `ProjectClosing` / `ProjectClosed` | Lifecycle |
| `string? GetProjectFile(string dir)` / `string GetProjectPath(string dir)` | Finds the first `.divp` in a directory and builds its path |
| `string GetProjectPath(string dir, string name)` / `string GetWorldPath(string dir, WorldData world)` | Paths for a named project file and a world file |
| `bool IsDivisionProject(string dir)` | Checks for a `.divp` |
| `bool LoadProject(string dir)` | Closes the current project, initializes assets/scripts, validates and scaffolds the directory, reads the first `.divp` and `.wld`, builds the world and raises `ProjectLoaded` |
| `bool SaveNewProject(string name, string dir)` | Creates the folder, writes project and world, scaffolds the solution, starts the asset/script systems and raises `ProjectLoaded` |
| `bool SaveCurrentProject()` | Saves the current project and world; returns false when no project or world is loaded, the save is blocked waiting for the first script compile, or writing fails |
| `void CloseProject()` | Calls `Unload` and `AppExit` on the current world, clears its systems, shuts down scripts/assets, drops every world and resets AppStart tracking |

Project files:

| File | API |
| --- | --- |
| `<name>.divp` | `DivisionProject` (name, version, last saved, `EditorLayoutData`) |
| `<name>.wld` | `WorldData` (name, next entity ID, entities and component data) |
| `Assets/<folder>.divmeta` | `FolderMetadata` (asset metadata dictionary) |

`EditorLayoutData` stores the dock tree, floating tab groups and per-window state, plus the legacy four-panel fields used by projects saved before the dockable layout existed:

| Type | Contents |
| --- | --- |
| `EditorLayoutData` | Legacy panel sizes/tab names, `EditorDockNodeData? DockTree` (null for old projects), `List<EditorFloatingGroupData> FloatingGroups` and `Clone()` |
| `EditorDockNodeData` | `Type` ("group" or "split"), `Orientation`, `Size`, `SizeType`, `Zone`, `Children`, `Tabs`, `SelectedTab`, `List<EditorWindowStateData> WindowStates` |
| `EditorWindowStateData` | `TabIndex`, `Type`, `Locked`, `LockKind`, `LockTargetId`, `LockTargetName` |
| `EditorFloatingGroupData` | `Node`, `X`, `Y`, `Width`, `Height` |

`DivisionProject` is serialized with `System.Text.Json`.

## World serialization

`DivisionEngine.Serialization` provides the world format:

```csharp
string json = Serialize.Default(WorldData.Current);
T? value = Deserialize.Default<T>(json);

Dictionary<string, string> fields = Serialize.Component(component);
Deserialize.SetComponentProperties(component, fields);
```

| Type | Contents |
| --- | --- |
| `WorldData` | `Name`, `NextEntityId`, `List<EntityData>`; static `WorldData.Current` snapshots the current world |
| `EntityData` | `uint Id`, `List<ComponentData>` |
| `ComponentData` | `TypeName` (full type name), `AssemblyName` (simple assembly name), `Dictionary<string, string> Properties` |

Component values are string-encoded. Vectors use `(x,y,z)`, matrices use 16 comma-separated values, asset references use `(AssetRef:{guid}:{type})` and curves use their own `(Curve:...)` text format. Vectors and matrices are formatted with the invariant culture; scalar values go through `ToString()`/`Parse` on the current culture. Deserialization looks up the component type by assembly-qualified name, then through the current script load context, then through every loaded assembly. This is what lets a project load before its script assembly is available and get reconstructed afterwards.

Serialization writes public and private instance fields except `static`, `const`, `readonly`, `[NonSerialized]` and compiler-generated backing fields. Deserialization sets only public fields, so keep persistent state public.

## Assets

### AssetDatabase

Static metadata store for the open project.

| Member | Purpose |
| --- | --- |
| `Dictionary<string, FolderMetadata> Folders` | Relative folder path → metadata |
| `Dictionary<string, AssetMetadata> AllAssetsByID` | GUID → metadata |
| `ProjectPath` / `AssetsPath` | Absolute paths; `ProjectPath` throws when no project is loaded |
| `event Action<string>? FolderChanged` | A folder was refreshed |
| `event Action? AssetsUpdated` | The database changed |
| `event Action<string>? AssetMoved` / `AssetRenamed` | An asset was moved or renamed; the argument is its GUID |
| `Initialize()` / `StartFileWatcher()` / `StopFileWatcher()` | Scan and watch disk |
| `RefreshFolder(path)` / `RefreshFolderTree(path)` / `SaveAll()` | Manual maintenance |
| `AssetType GetAssetType<T>()` / `GetAssetType(Type)` | Reads `[AssetType]` |
| `GetAssetMetadataByID`, `GetAssetsInFolder`, `GetAllAssets`, `GetAssetsByType`, `GetAssetFullPath` | Queries |
| `GetProjectRelativePath`, `IsAssetFolderPath` | Path helpers |

`AssetType` is `None`, `Texture`, `Script`, `SDF`, `Material`, `Audio`, `Font` or `Shader`. `GetAssetType` reads the `[AssetType]` attribute from an asset class; the file-extension mapping is applied by the asset scanner when it indexes files: `.png`/`.jpg`/`.jpeg`/`.bmp`/`.tga` → Texture, `.obj`/`.fbx`/`.gltf`/`.sdf`/`.sdflib`/`.dsdf` → SDF, `.mat` → Material, `.cs` → Script, `.shader`/`.hlsl` → Shader, `.wav`/`.mp3`/`.ogg` → Audio, `.ttf`/`.otf` → Font.

### Asset and AssetRef

```csharp
public abstract class Asset(AssetMetadata metadata)
{
    public string ID { get; protected set; }
    public string RelativePath { get; protected set; }
    public AssetMetadata Metadata { get; protected set; }
    public bool IsLoaded { get; protected set; }
    public abstract Task<bool> LoadAsync();
    public abstract void Unload();
}
```

`AssetRef` and `AssetRef<T>` store a GUID and expected type; `LoadedAsset` resolves through the current `ProjectManager.AssetManager`.

| Asset subclass | Exposes |
| --- | --- |
| `TextureAsset` | `Sampling`, `Dimension`, `MaxMipmap`, `CubemapLayout`, `GetPixelData()` |
| `AudioAsset` | `AudioData`, decoded `Clip`, `Duration` |
| `ScriptAsset` | `SourceCode`, `FullPath`, `CompileTarget`, `LastLoadedTimeUtc`, `ReloadIfChangedAsync()` |
| `SDFAsset` | `ModelData`, parsed `Document` and `DocumentWarnings` for `.dsdf` files |
| `MaterialAsset` | `MaterialData` (`JsonDocument`) |
| `FontAsset` | `FontData` |

### AssetManager

| Member | Behavior |
| --- | --- |
| `Asset? Get(string id)` / `T? Get<T>(string id)` | Cached lookup without loading |
| `AssetLoadState GetLoadState(string id)` | `Unloaded`, `Loading` or `Loaded` |
| `Task<T?> LoadAssetAsync<T>(string id)` | Load on demand, idempotent, type-checked |
| `void UnloadAsset(string id)` / `InvalidateAsset(string id)` / `UnloadAll()` | Cache control |
| `event Action<string, AssetLoadState>? AssetLoadStateChanged` | UI state |

`LoadAssetAsync<T>` returns null when the asset type has no loader. The factory currently creates `TextureAsset`, `MaterialAsset`, `ScriptAsset`, `SDFAsset` and `AudioAsset` instances; `FontAsset` is indexed and exposes `FontData`, but has no factory entry, so `LoadAssetAsync<FontAsset>` returns null.

## Scripting

`DivisionEngine.Projects.Scripting` owns runtime compilation.

| Type | Role |
| --- | --- |
| `ScriptCompilationPipeline` | Orchestrates manifest → compile → load |
| `IScriptCompiler` | Backend interface (`Name`, `Compile(manifest)` and an optional `Compile(manifest, progress)` overload) |
| `RoslynScriptCompiler` | Editor's backend; compiles player and editor assemblies |
| `ScriptManifest` | Project scripts split by target, assembly names and engine path |
| `ScriptCompileResult` | Success, diagnostics, duration, emitted assemblies |
| `ScriptDiagnostic` | Severity, message, file, line, column |
| `ScriptCompilationProgress` | Fraction, stage and pass ID for progress reporting |
| `ScriptLoadContext` | Collectible `AssemblyLoadContext` for compiled images |
| `CompiledAssembly` | Name, PE image and PDB |

`ScriptCompilationPipeline` public surface:

```csharp
ScriptCompilationPipeline.SetCompiler(new RoslynScriptCompiler());
ScriptCompilationPipeline.Initialize();

ScriptManifest? manifest = await ScriptCompilationPipeline.BuildManifestAsync();
ScriptCompileResult result = await ScriptCompilationPipeline.CompileAsync();
ScriptCompileResult refreshed = await ScriptCompilationPipeline.RefreshAndCompileAsync();

ScriptManifest? current = ScriptCompilationPipeline.CurrentManifest;
ScriptCompileResult? last = ScriptCompilationPipeline.LastResult;
ScriptLoadContext? context = ScriptCompilationPipeline.CurrentLoadContext;
IScriptCompiler compiler = ScriptCompilationPipeline.Compiler;
long passId = ScriptCompilationPipeline.CurrentPassId;
ScriptCompilationProgress progress = ScriptCompilationPipeline.LastProgress;
```

Events: `ManifestBuilt`, `CompilationStarted`, `CompilationProgress`, `CompilationCompleted`, `ScriptsLoaded`. `MarkDirty()` schedules a compile attempt after a 500 ms debounce (skipped while `AutoRecompileOnScriptChange` is false). `CompileAsync()` compiles the current manifest (building one first when none exists) and raises `CompilationCompleted`; `RefreshAndCompileAsync()` raises `CompilationStarted`, rebuilds the manifest and then compiles. `Shutdown()` unsubscribes from the asset database and unloads the current script context.

Manifest rules:

- Every `.cs` asset under `Assets` is included; non-C# script assets, non-C# files and dot-folders are skipped. HLSL `.shader`/`.hlsl` files are indexed as `Shader`, not `Script`, so they never reach Roslyn.
- Paths containing an `Editor` folder segment (case-insensitive, at any depth) go to the editor assembly; everything else goes to the player assembly.
- Both lists are sorted by relative path, case-insensitively, for deterministic output.
- The editor assembly is compiled against the player assembly's emitted image.
- `ScriptManifest.BuildFromProjectAsync` loads each script through `AssetManager`, refreshes it if the file changed on disk, and exposes `ProjectName`, `ProjectDirectory`, `PlayerScripts`, `EditorScripts`, `PlayerAssemblyName`, `EditorAssemblyName`, `EngineAssemblyPath`, `BuiltAtUtc`, `TotalScriptCount` and `HasScripts`.

`RoslynScriptCompiler` uses `LanguageVersion.Latest`, nullable enabled, unsafe allowed, debug optimization, deterministic output and portable PDBs, and injects the same implicit global usings as the generated projects. It references every trusted platform assembly plus every loaded assembly with a real file location. `InvalidateReferenceCache()` should be called after loading assemblies that scripts should see; the pipeline calls it automatically after loading new script assemblies.

`ScriptLoadContext` resolves only its own assemblies and returns null for everything else, so engine types keep resolving from the default context. That preserves `IComponent` identity across reloads.

### Hot reload contract

On a successful compile that produced a player assembly, the pipeline unloads the previous load context and loads the new images. `ProjectManager.OnScriptsLoaded` either:

- replays a pending `WorldData` snapshot into a new world (the snapshot from project load on the first compile, or a live snapshot taken when a later compile starts, when Reload World On Recompile is on), or
- calls `World.RegisterNewSystems()` to add new system types and replace recompiled ones.

Replaying a world calls `Unload` on the outgoing world, creates a fresh `World`, registers all systems, calls `CallAppStart()` and `CallAwake()`, switches the current world and rebinds the renderer. `RegisterNewSystems` matches by `Type.FullName` because recompilation produces new `Type` objects; it also removes systems from stale collectible contexts and replaces a same-name system when its assembly changed, so edited system code runs even when the world is not reloaded.

A live world snapshot is taken when a later recompile starts and is dropped when that compile fails. Saving is refused while the world is still waiting for its first script compile, because the on-disk world would otherwise be written without its script components.

The player host does not install a compiler. `ScriptCompilationPipeline.Compiler` falls back to a no-op compiler, so a standalone player loads a project without compiling its scripts. See [Scripting](Scripting).

## ProjectScaffolder

`ProjectScaffolder.EnsureScaffolding(name, dir)` writes:

- `<name>.sln`
- `<name>.Player.csproj` - targets `net10.0` and compiles `Assets/**/*.cs`, excluding `Assets/**/Editor/**/*.cs`
- `<name>.Editor.csproj` - targets `net10.0`, compiles `Assets/**/Editor/**/*.cs` and references the player project

Both projects enable nullable references, implicit usings and the latest language version, and reference the engine assembly plus every non-framework assembly loaded in the editor. The scaffolder rewrites only changed files, uses deterministic GUIDs, and detects the installed Visual Studio version through `vswhere` for the solution header. These files are for IDE tooling only; the runtime compiler ignores them.

## Example: create and save a project

```csharp
const string dir = @"C:\Projects\Demo";
const string name = "Demo";

WorldManager.CreateDefaultWorld(makeCurrent: true);

if (!ProjectManager.SaveNewProject(name, dir))
    throw new InvalidOperationException("Could not create the project.");

WorldManager.CurrentWorld!.CallAppStart();
WorldManager.CurrentWorld!.CallAwake();
ProjectManager.SaveCurrentProject();
```

A new project starts with the default world; the first save writes `Demo.divp`, `Demo.wld`, the solution files and the `Assets` folder.
