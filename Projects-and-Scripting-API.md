This page covers the project, asset and script-compilation APIs. For the user-facing workflow, see [Projects and Assets](Projects-and-Assets) and [Scripting](Scripting).

## ProjectManager

`DivisionEngine.Projects.ProjectManager` is a static service.

| Member | Behavior |
| --- | --- |
| `CurrentProjectName` / `CurrentProjectPath` / `CurrentProjectData` | Open project state |
| `bool IsCurrentLoaded` | True when a project is open |
| `AssetManager? AssetManager` | Asset cache for the open project |
| `event Action? ProjectLoaded` / `ProjectClosing` / `ProjectClosed` | Lifecycle |
| `bool IsDivisionProject(string dir)` | Checks for a `.divp` |
| `bool LoadProject(string dir)` | Closes the current project, initializes assets/scripts, reads the first `.divp` and `.wld`, builds the world |
| `bool SaveNewProject(string name, string dir)` | Creates the folder, writes project and world, scaffolds the solution |
| `bool SaveCurrentProject()` | Saves the current project and world |
| `void CloseProject()` | Unloads worlds, assets and scripts |

Project files:

| File | API |
| --- | --- |
| `<name>.divp` | `DivisionProject` (name, version, last saved, `EditorLayoutData`) |
| `<name>.wld` | `WorldData` (name, next entity ID, entities and component data) |
| `Assets/<folder>.divmeta` | `FolderMetadata` (asset metadata dictionary) |

`EditorLayoutData` holds the dock tree (`EditorDockNodeData`), floating groups (`EditorFloatingGroupData`) and the legacy four-panel fields. `DivisionProject` is serialized with `System.Text.Json`.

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
| `ComponentData` | `TypeName`, `AssemblyName`, `Dictionary<string, string> Properties` |

Component values are string-encoded with invariant culture. Vectors use `(x,y,z)`, matrices use 16 comma-separated values, and asset references use `(AssetRef:{guid}:{type})`. Deserialization looks up the component type by assembly-qualified name, then through the current script load context, then through every loaded assembly. This is what lets a project load before its script assembly is available and get reconstructed afterwards.

Serialization writes public and private instance fields except `static`, `const`, `readonly`, `[NonSerialized]` and compiler-generated backing fields. Deserialization sets only public fields, so keep persistent state public.

## Assets

### AssetDatabase

Static metadata store for the open project.

| Member | Purpose |
| --- | --- |
| `Dictionary<string, FolderMetadata> Folders` | Relative folder path → metadata |
| `Dictionary<string, AssetMetadata> AllAssetsByID` | GUID → metadata |
| `ProjectPath` / `AssetsPath` | Absolute paths |
| `event Action<string>? FolderChanged` | A folder was refreshed |
| `event Action? AssetsUpdated` | The database changed |
| `Initialize()` / `StartFileWatcher()` / `StopFileWatcher()` | Scan and watch disk |
| `RefreshFolder(path)` / `SaveAll()` | Manual maintenance |
| `AssetType GetAssetType<T>()` / `GetAssetType(Type)` | Reads `[AssetType]` |
| `GetAssetMetadataByID`, `GetAssetsInFolder`, `GetAllAssets`, `GetAssetsByType`, `GetAssetFullPath` | Queries |

`AssetType` is `None`, `Texture`, `Script`, `SDF`, `Material`, `Audio`, `Font` or `Shader`. Extension mapping lives in `AssetDatabase.GetAssetType`.

### Asset and AssetRef

```csharp
public abstract class Asset(AssetMetadata metadata)
{
    public string ID { get; }
    public string RelativePath { get; }
    public AssetMetadata Metadata { get; }
    public bool IsLoaded { get; }
    public abstract Task<bool> LoadAsync();
    public abstract void Unload();
}
```

`AssetRef` and `AssetRef<T>` store a GUID and expected type; `LoadedAsset` resolves through the current `ProjectManager.AssetManager`.

| Asset subclass | Exposes |
| --- | --- |
| `TextureAsset` | `Sampling`, `Dimension`, `MaxMipmap`, `CubemapLayout`, `GetPixelData()` |
| `AudioAsset` | `AudioData`, decoded `Clip`, `Duration` |
| `ScriptAsset` | `SourceCode`, `FullPath`, `CompileTarget`, `ReloadIfChangedAsync()` |
| `SDFAsset` | `ModelData` |
| `MaterialAsset` | `MaterialData` JSON |
| `FontAsset` | `FontData` |

### AssetManager

| Member | Behavior |
| --- | --- |
| `Asset? Get(string id)` / `T? Get<T>(string id)` | Cached lookup without loading |
| `AssetLoadState GetLoadState(string id)` | `Unloaded`, `Loading` or `Loaded` |
| `Task<T?> LoadAssetAsync<T>(string id)` | Load on demand, idempotent, type-checked |
| `void UnloadAsset(string id)` / `InvalidateAsset(string id)` / `UnloadAll()` | Cache control |
| `event Action<string, AssetLoadState>? AssetLoadStateChanged` | UI state |

## Scripting

`DivisionEngine.Projects.Scripting` owns runtime compilation.

| Type | Role |
| --- | --- |
| `ScriptCompilationPipeline` | Orchestrates manifest → compile → load |
| `IScriptCompiler` | Backend interface (`Name`, `Compile(manifest)`) |
| `RoslynScriptCompiler` | Editor's backend; compiles player and editor assemblies |
| `ScriptManifest` | Project scripts split by target, assembly names and engine path |
| `ScriptCompileResult` | Success, diagnostics, duration, emitted assemblies |
| `ScriptDiagnostic` | Severity, message, file, line, column |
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
```

Events: `ManifestBuilt`, `CompilationStarted`, `CompilationCompleted`, `ScriptsLoaded`. `MarkDirty()` schedules a compile after a 500 ms debounce.

Manifest rules:

- Every `.cs` asset under `Assets` is included; non-C# files and dot-folders are skipped.
- Paths containing an `Editor` folder segment go to the editor assembly; everything else goes to the player assembly.
- Both lists are sorted by relative path for deterministic output.
- The editor assembly is compiled against the player assembly's emitted image.

`RoslynScriptCompiler` uses the latest C# language version, nullable enabled, unsafe allowed, deterministic output, portable PDBs, and references every trusted platform assembly plus every loaded assembly. `InvalidateReferenceCache()` should be called after loading assemblies that scripts should see.

`ScriptLoadContext` resolves only its own assemblies and returns null for everything else, so engine types keep resolving from the default context. That preserves `IComponent` identity across reloads.

### Hot reload contract

On success the pipeline unloads the previous load context and loads the new images. `ProjectManager.OnScriptsLoaded` either:

- replays a serialized `WorldData` snapshot into a new world (first compile, or when Reload World On Recompile is on), or
- calls `World.RegisterNewSystems()` to instantiate only new system types.

`RegisterNewSystems` matches by `Type.FullName` because recompilation produces new `Type` objects.

The player host does not install a compiler. `ScriptCompilationPipeline.Compiler` falls back to a no-op compiler, so a standalone player loads a project without compiling its scripts. See [Scripting](Scripting).

## ProjectScaffolder

`ProjectScaffolder.EnsureScaffolding(name, dir)` writes:

- `<name>.sln`
- `<name>.Player.csproj` - compiles `Assets/**/*.cs`, excludes `Assets/**/Editor/**/*.cs`
- `<name>.Editor.csproj` - compiles `Assets/**/Editor/**/*.cs`, references the player project

It rewrites only changed files, uses deterministic GUIDs, and detects the installed Visual Studio version through `vswhere` for the solution header. These files are for IDE tooling only; the runtime compiler ignores them.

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
