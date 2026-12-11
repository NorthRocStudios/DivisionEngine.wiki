Scripts are ordinary C# files under a project's `Assets` folder. The editor compiles them at runtime with Roslyn, loads the resulting assemblies into a collectible context, and reloads the world when compilation succeeds. There is no build step or plugin manifest.

## Where scripts live

```
Assets/
├── PlayerController.cs              → {Project}.Player
├── Systems/
│   └── BobSystem.cs                 → {Project}.Player
└── Editor/
    └── CustomInspector.cs           → {Project}.Editor
```

- Any `.cs` file under `Assets` is a script asset.
- A file whose path contains an `Editor` folder at any depth compiles into the **editor assembly** and only loads in the editor.
- All other scripts compile into the **player assembly** first; the editor assembly is compiled afterwards and references the player assembly's emitted image.
- Scripts may declare components, systems and ordinary helper types. There is no attribute or registration call needed: a concrete `SystemBase` subclass is discovered automatically, and a concrete `IComponent` appears in the Properties window's Add Component list. Custom post-process effect components are the exception; see [Custom Post-Process Effects](Custom-Post-Process-Effects).
- Dot-folders and non-`.cs` files are ignored by the manifest.

The generated `.sln`, `.Player.csproj` and `.Editor.csproj` in the project folder exist for Visual Studio IntelliSense and debugging. They are refreshed on every project load and save, mirror the same split, and the runtime compiler does not read them.

## What you can write

### Components

```csharp
using DivisionEngine;
using DivisionEngine.Components.FieldAttributes;
using DivisionEngine.Projects.Assets;

public class Pickup : IComponent
{
    [Header("Pickup")]
    [Range(1f, 50f)] public float value = 10f;
    [Tooltip("Optional sound effect")]
    public AssetRef<AudioAsset> sound = default;

    public IComponent Clone() => new Pickup { value = value, sound = sound };
}
```

State must be public fields (`Clone` included). The inspector and serializer use reflection over fields, and every component must provide a deep `Clone()` for duplication, undo and play-mode snapshots. See [Components API](Components-API).

### Systems

```csharp
using DivisionEngine;
using DivisionEngine.Components;
using DivisionEngine.MathLib;
using DivisionEngine.Systems;

public class PickupBobSystem : SystemBase
{
    public override void Update()
    {
        foreach (var (id, transform, pickup) in W.QueryData<Transform, Pickup>())
        {
            float y = 0.5f + math.sin(TimeSystem.TimeF * 2f) * 0.15f;
            transform.position = new float3(transform.position.x, y, transform.position.z);
        }
    }
}
```

Override `Update`, `FixedUpdate`, `Render`, `EditorUpdate`, `Awake`, `Unload`, `AppStart` or `AppExit` as needed, and set `Priority` to order systems. A class that overrides nothing is inert.

### Singletons

The **New Singleton** template is a component that publishes itself through a static property. It is a convenient global access point for a single game-state entity. Keep in mind that a world restore or reload constructs new instances; clear or re-check the static reference if your code keeps one.

### Compute shaders

The **New Compute Shader** template creates a `[Shader]` struct with a `[Kernel]` method. DivisionCompute translates it to HLSL and runs it on the GPU; see [Rendering API](Rendering-API) for the attributes and dispatch pattern.

### Post-process effects

The **New Post Process Shader** and **New Post Process Effect** templates create the two halves of a project-defined effect: a `[Shader]` struct marked `[CustomPostProcess]` with `inputTexture`/`outputTexture` resources and an `Execute` kernel, plus a `CustomPostProcessComponent` marked `[CustomPostProcess(typeof(...))]` that supplies the shader's non-resource uniforms and is added to a camera's `PostProcessing` card. See [Custom Post-Process Effects](Custom-Post-Process-Effects) for the contract, ordering and hot reload.

## Compilation and reload

`ScriptCompilationPipeline` orchestrates the cycle:

1. `ScriptManifest.BuildFromProjectAsync` walks `AssetDatabase.GetAssetsByType(AssetType.Script)`, loads each source, reloads changed files, and splits them into player and editor lists. Non-`.cs` files and paths under dot-folders are dropped.
2. `RoslynScriptCompiler` compiles the player assembly: latest C# language version, debug optimization, nullable enabled, unsafe allowed, deterministic, portable PDB, references every runtime and loaded assembly, and injects the same implicit global usings the generated projects enable.
3. The editor assembly is compiled against the player image.
4. `ScriptLoadContext` loads the images into a collectible `AssemblyLoadContext`; the previous context is unloaded. Framework and engine assemblies resolve against the default context, so script `IComponent` types are the host's type.
5. `ScriptsLoaded` fires. `ProjectManager` either registers new systems or replays a world snapshot so components from the new assembly can be reconstructed.

Each pass reports `CompilationProgress` (fraction, stage and a pass id that lets the UI discard results from a superseded pass). `CompilationStarted`, `CompilationCompleted` and `ScriptsLoaded` bracket the pass, and `LastResult`, `CurrentManifest` and `CurrentLoadContext` expose its outcome.

Triggers:

- Project load runs an initial compile.
- `AssetDatabase.AssetsUpdated` and `FolderChanged` call `MarkDirty()`; a compile runs after a 500 ms debounce. The **Auto Recompile On Script Change** setting controls this.
- The Console's `recompile`/`build` command and the script's Properties page **Recompile Project** button request a compile immediately.
- The **Reload World On Recompile** setting (default on) replays the world after a successful compile; when off, the live world is kept and `RegisterNewSystems` replaces recompiled systems and registers new types in place.

Compile failures produce `ScriptDiagnostic` entries with file, line and column, shown in the Console and the script's Properties page. The current world keeps running. A save is blocked until the first successful compile after project load, so a project cannot be saved with script components missing.

## Hot reload behavior

- Recompilation creates new `Type` objects, so systems are matched by `SystemBase` full name. A system instance whose type came from the previous script assembly is unloaded and replaced by the new assembly's type, so edited code runs but that instance's runtime state is lost. Systems whose type did not change keep running; genuinely new types are instantiated and given `Awake`, and `AppStart` runs once per system type per process.
- With world replay enabled, the live world is serialized when the compile starts, the old world is unloaded, and a new `World` is materialized from the snapshot. Entity IDs and component values are preserved; runtime-only state (cached references, event subscriptions) is not.
- A failed recompile discards the snapshot it took, so the next successful compile does not replay stale data. The first compile after project load is the exception: its snapshot stays pending so saving remains blocked until a compile succeeds.
- The renderer is rebound to the new world after a replay.

## Editor and player

The editor installs the Roslyn compiler at startup: `App.OnFrameworkInitializationCompleted` calls `ScriptCompilationPipeline.SetCompiler(new RoslynScriptCompiler())`, which keeps the engine core free of a Roslyn dependency. The CLI compile and test commands install one the same way.

`DivisionEngine.Player` never does. `GameStartup` loads the project and enters play mode, but `ScriptCompilationPipeline.Compiler` stays on its `NullScriptCompiler`, so project scripts are not compiled in a standalone player run. Script-heavy projects should be tested through the editor's play mode until the player gains a compiler host.

Editor-only scripts (inside an `Editor` folder) are compiled into the editor assembly and are never part of the player script manifest. They are the place for editor tooling that references Avalonia or editor types.

## Visual Studio workflow

Double-clicking a script in the Assets window calls `VisualStudioLauncher.OpenSolution`, which:

- Finds the project's `.sln` (or the first solution in the folder).
- Locates `devenv.exe` through the registry, `vswhere`, or the standard Visual Studio 2022 install locations (Enterprise, Professional, Community and Build Tools).
- Reuses a running Visual Studio instance that already has the solution open, or starts a new one.
- Opens the requested file with `File.OpenFile`.

If Visual Studio cannot be found, the solution opens through its shell association; when the project has no `.sln`, nothing opens. The generated project files are refreshed on every project load and save, so they do not need to be maintained by hand.

## Settings that affect scripts

| Setting | Default | Effect |
| --- | --- | --- |
| Auto Recompile On Script Change | On | Watch asset changes and compile after the debounce |
| Reload World On Recompile | On | Replay the world snapshot after a successful compile |
| Auto Save | On | Saves the project periodically and on exit; does not rebuild scripts |

## Command line checks

| Command | Checks |
| --- | --- |
| `selftest` | Serialization, snapshots, undo, matrix accessors and terrain noise |
| `nodetest` | Node graph registry, typing, evaluation, cycles and serialization |
| `scripttest` | The script pipeline end to end: manifest, player/editor compilation, load context and world reload. With `--project <dir>` it imports an existing project's `.cs` files instead of the generated suite |
| `recompile` (`build`) | Compiles a project's scripts with the editor's pipeline and prints each diagnostic with file, line and column; exits 1 when compilation fails |
| `diagnostics` (`diag`) | The same compile with only the diagnostic list |
| `count` | Prints log and diagnostic counts for a compiled project |

The project commands take `--project <dir>` (default: the current directory) and `--verbose` to include `Info` diagnostics. None of these commands needs the editor UI open; see [Division CLI](Division-CLI) for the complete option list.
