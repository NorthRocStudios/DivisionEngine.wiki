Most gameplay code never touches the renderer directly: it edits components and lets `SDFRenderSystem` build the GPU data. This page covers the public rendering types for code that needs more control.

## RenderPipeline

`DivisionEngine.Rendering.RenderPipeline` owns the GPU device, the shaders and the frame loop. There is one per process, exposed as `RenderPipeline.Instance`.

| Member | Purpose |
| --- | --- |
| `RenderPipeline? Instance` | Current pipeline |
| `World? boundWorld` | World currently being rendered |
| `DivisionComputeContext? Context` | Direct3D 11 compute context, valid after the pipeline loads |
| `IWindow? RendererWindow` | Silk.NET window in windowed mode |
| `RunMode Mode` | `Windowed` or `Embedded` |
| `bool BindCurrentWorld()` / `void UnbindWorld()` | Attach or detach `WorldManager.CurrentWorld` |
| `void Run(double fps, bool editorMode)` | Create the window and run the render loop (player) |
| `void RunEmbedded(double fps)` | Run the renderer on a background thread with no window (editor) |
| `void StopEmbedded()` | Stop the embedded loop |
| `void SetEmbeddedViewportSize(int width, int height)` | Resize the embedded target |
| `bool TryCopyEmbeddedFrame(IntPtr destination, int width, int height)` | Copy the latest frame into an Avalonia bitmap |
| `void Stop()` | Close the render loop |
| `float4[]? Pixels` | Latest read-back colour buffer |
| `float4[]? DepthNormalPixels` | Depth and normal read-back |
| `uint2[]? ObjectIDs` | Per-pixel `(primitive, entity)` IDs used for picking |
| `uint[]? HandleIds` / `IconIds` / `CustomShapeIds` | Editor overlay hit-test buffers |
| `DebugMode CurrentDebugMode` | Shading debug view (see below) |
| `void ReloadShaders()` | Drop all compiled shaders and rebuild on the next frame |
| `void ResetDenoiseHistory()` | Clear temporal denoise history |
| `float4[]? RenderSingleFrame(int width, int height)` | Offscreen single frame |
| `float4[]? RenderFixedFrames(int width, int height, int count, double fixedDelta)` | Deterministic sequence |
| `BenchmarkResult Benchmark(int width, int height, int frames, int warmup, double move)` | Frame-time stats |
| `void ShowHandles(float3 position, float scale = 1f)` / `HideHandles()` | Transform gizmo |
| `uint GetHandleAtPosition(int x, int y)` | Gizmo picking |
| `void ShowIcon(float3 position, IconType icon, float3 direction, uint entityId)` / `HideIcon` / `ClearIcons` | Viewport icons |

Events: `Close`, `InputContextCreated`, `FrameAvailable`.

### Threading

`RenderPipeline.SyncLock` serialises access to the GPU state. The editor runs the renderer on a dedicated thread (`RunEmbedded`) while the simulation ticks on the Avalonia UI thread; the player runs the window/render loop on the main thread and the simulation on a background task. Systems' `Render` callbacks execute on the render thread, and `SDFRenderSystem` writes its prepared DTOs there. Do not create/dispose GPU resources from `Update` without taking `SyncLock`.

### Frame data

Every frame the pipeline calls `boundWorld.CallRender()`. `SDFRenderSystem` implements that callback and fills three public static structures:

| Member | Contents |
| --- | --- |
| `SDFRenderSystem.PreparedWorldDTO` | Camera, environment, sky, fog and wind parameters |
| `SDFRenderSystem.PreparedSDFObjectsDTO` | One `SDFObjectDTO` per shape, with transform, material and effect flags |
| `SDFRenderSystem.PreparedLightsDTO` | Directional, point and area lights |
| `SDFRenderSystem.WorldDataBuffer` | The world DTO uploaded as a structured buffer |
| `SDFRenderSystem.GetFullWorldSDFData()` | Rebuilds the three structures from the current world |
| `SDFRenderSystem.UploadWorldData(DivisionComputeContext)` | Uploads the world buffer |

`SDFObjectDTO` is the complete per-object description: entity ID, primitive type, transform, bounds, material values, texture metadata indices and effect flags. `SDFLightDTO` uses `type` 0 = directional, 1 = point, 2 = spherical area, 3 = rectangular area. The structs are public, so a custom pass can consume the same data the built-in shader uses.

DTO layout rules that bite custom shaders:

- Structured buffers use natural packed alignment; a `bool` in a DTO must be `int`, and `bool2` is rejected as an element.
- Area light `size` is uploaded as **half extents**.
- Infinite objects (planes, terrain) use a huge bounding radius so they are never culled.

## TextureSystem

`DivisionEngine.Systems.TextureSystem` packs every project texture into one flat GPU buffer plus a metadata table.

| Member | Purpose |
| --- | --- |
| `uint[]? AllTextureData` | All mip levels, texture after texture |
| `TextureMetadata[]? AllTextureMetadata` | Resolution, buffer offset, mip count, cubemap layout |
| `event Action? UpdatedTextureData` / `StartedLoadingTextureData` | Buffer lifecycle |
| `float TextureLoadProgress` | 0–1 progress while decoding |
| `void MarkDirty()` | Request a full rebuild (used by **Edit → Reload Textures**) |
| `Task LoadAllTexturesAsync()` | Decode, mip-generate and pack in parallel |
| `int GetTextureMetadataIndex(string assetId)` | Index into `AllTextureMetadata`, `-1` if unloaded |
| `void FreeCPUTextureData()` | Release the CPU copy after upload |
| `int InstallTestTexture(...)` / `ClearTestTextures()` | Deterministic test textures |

Texture import settings come from the asset metadata: `Sampling` (`Point`, `Bilinear`), `TextureType` (`Texture2D`, `Texture3D`, `Cubemap`), `MaxMipmap` (0–16) and `CubemapLayout` (`None`, `Equirectangular`, `Cross`, `VerticalCross`). See [Materials and Textures](Materials-and-Textures).

Terrain has an equivalent `TerrainSystem` surface: `AllTerrainData`, `AllTerrainMetadata`, `AllTerrainChunkInfo`, `DataVersion`/`ChunkInfoVersion`, `ConsumeTerrainUploads`, and `GetTerrainMetadataIndex(entityId)`.

## Custom compute shaders

DivisionCompute compiles C# shader structs to HLSL and dispatches them through Direct3D 11. The attributes live in the `DivisionEngine` namespace (from the DivisionCompute package), and the resource types in `DivisionEngine.Graphics`.

```csharp
using DivisionEngine;
using DivisionEngine.Graphics;

[Shader]
public struct FillShader
{
    [ShaderResource] public RWBuffer<float> Output;

    [Kernel(8, 8, 1)]
    public void Execute(uint3 id)
    {
        Output[id.x] = id.x;
    }
}
```

- `[Shader]` marks a struct; plain fields become uniform values in a constant buffer, `[ShaderResource]` fields become UAVs/SRVs in declaration order.
- `[Kernel(x, y, z)]` marks a `void Execute(uint3 id)` method as the entry point; `(8,8,1)` becomes `[numthreads(8,8,1)]`.
- The shader source file is tracked automatically through `[Shader]`'s caller-path capture; pass an explicit path with `[Shader("Shaders/MyShader.cs")]` when the file moves.

Dispatch through the pipeline's context:

```csharp
DivisionComputeContext context = RenderPipeline.Instance!.Context!;
using DivisionShader shader = context.CompileShader(typeof(FillShader));
using RWBuffer<float> output = context.CreateRWBuffer<float>(1024);

int kernel = shader.FindKernel("Execute");
shader.SetUav("Output", output);
shader.Dispatch(kernel, 128, 1, 1); // 128 groups × 8 threads = 1024 values
```

`DivisionShader` exposes `SetFloat/SetInt/SetUInt/SetBool`, vector setters, `SetUav`, `SetSrv`, `SetConstantBuffer`, `FindKernel`, `Dispatch`/`Dispatch2D`. `DivisionComputeContext` creates structured buffers, constant buffers, 2D/3D textures and UAVs. Resource slot order is declaration order because the translator emits explicit registers.

The engine's own post-process and SDF shaders are built this way. They are not registered for third-party replacement: adding a new pipeline stage or a new primitive type requires changing the engine's internal shader and `SDFRenderSystem`.

## Editor overlays

`DivisionEngine.Rendering.Handles` draws world-space lines, circles, wire spheres and bounds that are rasterised into the frame and picked by the editor:

```csharp
Handles.DrawLine(entityId, start, end, ColorPalette.Lime, thickness: 2f);
Handles.DrawWireCircle(entityId, center, radius, ColorPalette.Orange);
Handles.DrawWireSphere(entityId, center, radius, ColorPalette.Cyan);
Handles.Clear();
```

`RenderPipeline.ShowHandles`/`HideHandles` control the built-in translate/rotate/scale gizmo, and `ShowIcon` places a camera/light/speaker icon at a world position for the World and Environment windows.

## Debug views

`RenderPipeline.DebugMode` values 0–9 are exposed directly:

| Value | View |
| --- | --- |
| 0 | Shaded |
| 1 | Depth |
| 2 | World normals |
| 3 | Object ID |
| 4 | Ray steps |
| 5 | Shadows |
| 6 | BRDF |
| 7 | Specular |
| 8 | Diffuse |
| 9 | Mip levels |

The SDF shader additionally handles 11 = per-pixel roughness, 12 = material flags and 13 = reflection cutoff mask; the CLI exposes those through `--debug-mode`. `--cli shot --debug-mode 10` is listed in the CLI help for terrain LOD levels, but the current shader has no matching branch.

## Test and capture hooks

For deterministic tools:

- `RenderPipeline.DeterministicCapture` disables checkerboard jitter.
- `ForceCenteredSampling`, `SampleCountOverride`, `FrameCountOverride`, `CheckerboardOverride`, `VoxelModeOverride`, `VoxelResolutionOverride` override render settings without touching user settings.
- `DenoiseChannelDebug` selects reflection/refraction/base output.
- `RenderSingleFrame`, `RenderFixedFrames` and `Benchmark` are the same entry points the CLI uses.

See [Division CLI](Division-CLI) for the commands built on these hooks.
