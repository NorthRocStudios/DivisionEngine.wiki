Division Engine is split into a runtime library and two executables. Most extension code references the runtime library only; editor extensions also reference the editor executable.

## Assemblies

| Assembly | Namespace root | Role |
| --- | --- | --- |
| `DivisionEngine` (`DivisionEngine.Core.dll`) | `DivisionEngine` | ECS, components, rendering, projects/assets, scripting, audio, input, node graph |
| `DivisionEngine.Editor` | `DivisionEngine.Editor` | Avalonia editor, editor windows and view models, headless CLI |
| `DivisionEngine.Player` | `DivisionEngine.Player` | player entry point and window/input setup |

All three target `net10.0` with nullable reference types enabled. The core and editor assemblies are signed.

## Namespaces

| Namespace | Contents |
| --- | --- |
| `DivisionEngine` | `World`, `IComponent`, `SystemBase`, `EngineCore`, `WorldManager`, `W`, `Debug` |
| `DivisionEngine.Components` | `Transform`, `Name`, `Camera`, `Player`, `EditorCamera`, `Environment` |
| `DivisionEngine.Components.FieldAttributes` | Inspector attributes (`Tooltip`, `Range`, `Header`, …) |
| `DivisionEngine.Components.Lights` | `DirectionalLight`, `PointLight`, `AreaLight` |
| `DivisionEngine.Components.SDFs` | `SDFMaterial`, `SDFTerrain`, primitives, fractals, effects |
| `DivisionEngine.Components.Audio` | `AudioSource`, `AudioListener` |
| `DivisionEngine.Systems` | Built-in systems such as `SDFRenderSystem`, `TextureSystem`, `AudioSystem`, `TimeSystem` |
| `DivisionEngine.Rendering` | `RenderPipeline`, SDF DTOs, texture metadata, `Handles` |
| `DivisionEngine.Projects` | `ProjectManager`, `DivisionProject`, project scaffolding |
| `DivisionEngine.Projects.Assets` | `Asset`, `AssetRef<T>`, `AssetDatabase`, `AssetManager` |
| `DivisionEngine.Projects.Scripting` | `ScriptCompilationPipeline`, `IScriptCompiler`, manifests and load context |
| `DivisionEngine.Serialization` | `Serialize`, `Deserialize`, `WorldData`, `ComponentData` |
| `DivisionEngine.Audio` | `AudioEngine`, `AudioVoice`, `AudioClip`, FFT/spectrum analysis |
| `DivisionEngine.Input` | `InputSystem`, `KeyCode`, `MouseCode` |
| `DivisionEngine.Nodes` | `Node`, `NodeGraph`, `NodePort`, node attributes and registry |
| `DivisionEngine.Settings` | `EngineSettings`, `SettingsManager` |
| `DivisionEngine.MathUtilities` | Engine-side math helpers (`Math`, `Quaternion` helpers, `ColorPalette`, `Random`) |

DivisionMath types (`float3`, `float4x4`, `math`, …) live in `DivisionEngine.MathLib` in the `NorthRoc.DivisionMath` package. The core project aliases the usual HLSL names globally, so engine code can write `float3` without an extra `using`. DivisionCompute provides the `[Shader]`, `[Kernel]` and `[ShaderResource]` attributes and the Direct3D 11 runtime; see [DivisionMath and DivisionCompute](DivisionMath-and-DivisionCompute).

## Conventions

- **Components are plain classes implementing `IComponent`.** Their state lives in public fields. The inspector and the world serializer both inspect fields, not properties.
- **Systems derive from `SystemBase`.** Every non-abstract subclass loaded in the application domain is instantiated and registered when a world is created. Only overridden callbacks are scheduled.
- **The current world is ambient.** `WorldManager.CurrentWorld` holds it, and the static `W` class forwards the common `World` members to it. Code inside a system can simply call `W.QueryData<...>()`.
- **Asset references are IDs, not paths.** Components store `AssetRef<TextureAsset>`, `AssetRef<AudioAsset>`, and so on; `AssetRef<T>.LoadedAsset` resolves the live asset through `ProjectManager.AssetManager`.
- **Math is shared with the GPU.** Use DivisionMath types and the `math` intrinsics so the same code can run in a `[Shader]` struct.
- **Inspector markup is opt-in.** Add `[Tooltip]`, `[Range]`, `[Header]` and friends to shape the Properties window without writing editor code.

## API guides

| Guide | Covers |
| --- | --- |
| [DivisionMath and DivisionCompute](DivisionMath-and-DivisionCompute) | Vector/matrix math and C#-to-HLSL compute shaders |
| [ECS API](ECS-API) | `World`, entities, components, queries, systems, play mode |
| [Components API](Components-API) | `IComponent`, field attributes, asset references, custom components |
| [Rendering API](Rendering-API) | `RenderPipeline`, SDF data transfer objects, textures, custom compute shaders |
| [Node Graph API](Node-Graph-API) | Nodes, ports, graphs, registry, editor view models |
| [Projects and Scripting API](Projects-and-Scripting-API) | Projects, assets, Roslyn compilation, hot reload |
| [Runtime Services API](Runtime-Services-API) | Input, audio, settings, time and logging |

## A minimal script

Save this under a project's `Assets` folder. It compiles into the project's player assembly and appears in the Add Component menu.

Project scripts do not inherit the engine's global `float3` aliases, so include `using DivisionEngine.MathLib;` (or fully qualify the types) when a script uses DivisionMath vectors or `math`.

```csharp
using DivisionEngine;
using DivisionEngine.Components.FieldAttributes;

public class Spin : IComponent
{
    [Range(0f, 10f)] public float speed = 1f;

    public IComponent Clone() => new Spin { speed = speed };
}
```

To actually spin something, add a system that reads the component and writes the transform:

```csharp
using DivisionEngine;
using DivisionEngine.Components;
using DivisionEngine.MathLib;
using DivisionEngine.MathUtilities;
using DivisionEngine.Systems;

public class SpinSystem : SystemBase
{
    public override void Update()
    {
        foreach (var (entity, spin, transform) in W.QueryData<Spin, Transform>())
        {
            float4 delta = Quaternion.CreateFromAxisAngle(new float3(0, 1, 0), spin.speed * TimeSystem.DeltaTimeF);
            transform.rotation = Quaternion.Multiply(delta, transform.rotation).Normalize();
        }
    }
}
```
