Division Engine is split into a runtime library and two executables. Most extension code references the runtime library only; editor extensions also reference the editor executable.

## Assemblies

| Assembly | Namespace root | Role |
| --- | --- | --- |
| `DivisionEngine.Core.dll` | `DivisionEngine` | ECS, components, rendering, projects/assets, scripting contracts, audio, input, node graph, DSDF |
| `DivisionEngine.Editor.dll` | `DivisionEngine.Editor` | Avalonia editor, editor windows and view models, headless CLI |
| `DivisionEngine.Player.dll` | `DivisionEngine.Player` | player entry point, Silk.NET window and input setup |

All three target `net10.0` with nullable reference types enabled and unsafe blocks allowed. The assemblies are not strong-name signed; `DivisionKey.snk` exists in the repository but no project references it.

Runtime dependencies: Avalonia 12.2 (editor), Silk.NET 2.23 (windowing and OpenAL), SkiaSharp (image decode), Microsoft.CodeAnalysis.CSharp 5.12 (editor-only script compilation), NVorbis (Ogg), and the NorthRoc `DivisionMath` 0.3.1 and `DivisionCompute` 0.5.1 packages. When sibling `DivisionTranslate/DivisionCompute` checkouts exist next to the repository they are referenced instead of the packages; see [DivisionMath and DivisionCompute](DivisionMath-and-DivisionCompute).

## Namespaces

| Namespace | Contents |
| --- | --- |
| `DivisionEngine` | `World`, `IComponent`, `SystemBase`, `SystemRuntimeStats`, `EngineCore`, `WorldManager`, `W`, `Debug` |
| `DivisionEngine.Components` | `Transform`, `Name`, `Enabled`, `Camera`, `Player`, `EditorCamera`, `Environment` |
| `DivisionEngine.Components.FieldAttributes` | Inspector attributes (`Tooltip`, `Range`, `Header`, `Foldout`, `Color`, `Rotation`, …) |
| `DivisionEngine.Components.Lights` | `DirectionalLight`, `PointLight`, `AreaLight` |
| `DivisionEngine.Components.SDFs` | `SDFMaterial`, `SDFTerrain`, `SDFTerrainMaterial`, primitives, fractals, effects |
| `DivisionEngine.Components.SDFs.Effects` | `Shadows`, `Reflections`, `Refractions`, `VolumetricFog`, `PostProcessing`, `CustomPostProcessComponent` |
| `DivisionEngine.Components.Audio` | `AudioSource`, `AudioListener` |
| `DivisionEngine.Systems` | Built-in systems such as `SDFRenderSystem`, `TextureSystem`, `TerrainSystem`, `AudioSystem`, `TimeSystem` |
| `DivisionEngine.Rendering` | `RenderPipeline`, SDF DTOs, `Handles`, `TextureMetadata`, `CustomPostProcessRegistry` |
| `DivisionEngine.Rendering.Denoising` | `UnifiedDenoiseShader`, `TemporalDenoiseShader`, `DenoiseResolveShader`, `ReflectionReconstructionShader` |
| `DivisionEngine.Rendering.Terrain` | Terrain bake/stream shaders, `TerrainRendering`, `TerrainGrass` |
| `DivisionEngine.Rendering.VoxelSDF` | Voxel clipmap renderer, bake shader and DTOs |
| `DivisionEngine.Projects` | `ProjectManager`, `DivisionProject`, project scaffolding |
| `DivisionEngine.Projects.Assets` | `Asset`, `AssetRef<T>`, `AssetDatabase`, `AssetManager`, `SDFAsset` |
| `DivisionEngine.Projects.Scripting` | `ScriptCompilationPipeline`, `IScriptCompiler`, manifests and load context |
| `DivisionEngine.Serialization` | `Serialize`, `Deserialize`, `WorldData`, `ComponentData` |
| `DivisionEngine.Dsdf` | DSDF document model, reader/writer, validator, evaluator and graph converter |
| `DivisionEngine.Audio` | `AudioEngine`, `AudioVoice`, `AudioClip`, FFT/spectrum analysis |
| `DivisionEngine.Input` | `InputSystem`, `KeyCode`, `MouseCode` |
| `DivisionEngine.Nodes` | `Node`, `NodeGraph`, `NodePort`, node attributes and registry |
| `DivisionEngine.Nodes.Geometry` | DSDF geometry operator nodes, `GeometryOutputNode`, `ControlNode` |
| `DivisionEngine.Nodes.Math`, `DivisionEngine.Nodes.Values`, `DivisionEngine.Nodes.Sdf` | Built-in value, math and shape node classes |
| `DivisionEngine.Settings` | `EngineSettings`, `SettingsManager` |
| `DivisionEngine.MathUtilities` | Engine-side math helpers (`Math`, `Quaternion`, `Curve`, `ColorPalette`, `Random`) |

DivisionMath types (`float3`, `float4x4`, `math`, …) live in `DivisionEngine.MathLib` in the `NorthRoc.DivisionMath` package. The core and editor projects alias the usual HLSL names globally, so engine code can write `float3` without an extra `using`. DivisionCompute provides the `[Shader]`, `[Kernel]` and `[ShaderResource]` attributes and the Direct3D 11 runtime; see [DivisionMath and DivisionCompute](DivisionMath-and-DivisionCompute).

## Conventions

- **Components are plain classes implementing `IComponent`.** Their state lives in public fields. The inspector and the world serializer both inspect fields, not properties.
- **Systems derive from `SystemBase`.** Every non-abstract subclass loaded in the application domain is instantiated and registered when a world is created. Only overridden callbacks are scheduled, each callback list sorted by `Priority` ascending.
- **The current world is ambient.** `WorldManager.CurrentWorld` holds it, and the static `W` class forwards the common `World` members to it. Code inside a system can simply call `W.QueryData<...>()`.
- **Entities are enabled by default.** Adding an `Enabled` component whose `isEnabled` is false switches the entity off. Test with `W.IsEntityEnabled(id)` / `World.IsEntityEnabled(id)`, because a missing component means enabled. See [ECS and Components](ECS-and-Components).
- **Asset references are IDs, not paths.** Components store `AssetRef<TextureAsset>`, `AssetRef<AudioAsset>`, and so on; `AssetRef<T>.LoadedAsset` resolves the live asset through `ProjectManager.AssetManager`.
- **Math is shared with the GPU.** Use DivisionMath types and the `math` intrinsics so the same code can run in a `[Shader]` struct.
- **Inspector markup is opt-in.** Add `[Tooltip]`, `[Range]`, `[Header]`, `[Foldout]` and friends to shape the Properties window without writing editor code.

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
| [Animation Curves](Animation-Curves) | The `Curve` data type and its inspector |
| [Custom Post-Process Effects](Custom-Post-Process-Effects) | The `[CustomPostProcess]` shader/component contract |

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
            if (!W.IsEntityEnabled(entity)) continue;

            float4 delta = Quaternion.CreateFromAxisAngle(new float3(0, 1, 0), spin.speed * TimeSystem.DeltaTimeF);
            transform.rotation = Quaternion.Multiply(delta, transform.rotation).Normalize();
        }
    }
}
```

See [Scripting](Scripting) for how the editor compiles and reloads project code.
