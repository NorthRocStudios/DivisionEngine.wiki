Most gameplay code never touches the renderer directly: it edits components and lets `SDFRenderSystem` build the GPU data. This page covers the public rendering types for code that needs more control.

## RenderPipeline

`DivisionEngine.Rendering.RenderPipeline` owns the GPU device, the shaders and the frame loop. There is one per process, exposed as `RenderPipeline.Instance`.

| Member | Purpose |
| --- | --- |
| `RenderPipeline? Instance` | Current pipeline |
| `World? boundWorld` | World currently being rendered (public field) |
| `DivisionComputeContext? Context` | Direct3D 11 compute context, created on the first frame or by `EnsureDevice()` |
| `bool EnsureDevice()` | Create the device without rendering a frame |
| `IWindow? RendererWindow` | Silk.NET window in windowed mode |
| `RunMode Mode` | `Windowed` or `Embedded` |
| `bool BindCurrentWorld()` / `void UnbindWorld()` | Attach or detach `WorldManager.CurrentWorld`; both reset denoise history |
| `void Run(double defaultFPS, bool editorMode)` | Create the window and run the render loop (player) |
| `void RunEmbedded(double targetFps)` | Run the renderer on a background thread with no window (editor) |
| `void StopEmbedded()` | Stop the embedded loop |
| `void SetEmbeddedViewportSize(int width, int height)` | Resize the embedded target |
| `int EmbeddedWidth` / `EmbeddedHeight` | Current embedded target size |
| `bool TryCopyEmbeddedFrame(IntPtr destAddress, int destWidth, int destHeight)` | Copy the latest BGRA frame into an Avalonia bitmap; false on a size mismatch |
| `bool Stop()` | Close the render window; false when no window is open |
| `void UpdateDpiScale(float scale)` | DPI scale used to convert input coordinates |
| `float4[]? Pixels` | Latest read-back colour buffer |
| `float4[]? DepthNormalPixels` | Depth (r) and world normal (gba) read-back |
| `uint2[]? ObjectIDs` | Per-pixel `(primitive, entity)` IDs used for picking |
| `uint[]? HandleIds` / `IconIds` / `CustomShapeIds` | Editor overlay hit-test buffers; `IconIds` stores `entityId + 1`, 0 = no icon |
| `bool HasIdReadback` / `void RequestIdReadback()` | The four ID buffers are copied back only for frames that request it (offscreen renders always copy them) |
| `DebugMode CurrentDebugMode` | Shading debug view (see below) |
| `void ReloadShaders()` | Drop every compiled shader and the clipmap so the next frame recompiles and rebakes |
| `void ResetDenoiseHistory()` | Drop the temporal denoise history and previous camera frame |
| `float4[]? RenderSingleFrame(int width, int height)` | Offscreen frame (renders twice to warm lazily created buffers) |
| `float4[]? RenderFixedFrames(int width, int height, int frameCount, double fixedDelta)` | Deterministic sequence at a fixed time step |
| `BenchmarkResult Benchmark(int width, int height, int frames, int warmupFrames = 10, float cameraMovePerFrame = 0f)` | Frame-time statistics (`AverageMs`, `MedianMs`, `P95Ms`, `Fps`) |
| `VoxelClipmapRenderer? VoxelClipmap` | Clipmap owned by the pipeline, once a voxel frame has run |
| `void ShowHandles(float3 position, float scale = 1.0f)` / `HideHandles()` | Transform gizmo |
| `void ShowGrid(GridPlane plane, float cellSize = 1.0f)` / `HideGrid()` | Editor gridlines (editor overlay only) |
| `uint GetHandleAtPosition(int screenX, int screenY)` | Gizmo picking |
| `uint GetIconAtPosition(int screenX, int screenY)` / `bool TryGetIconAtPosition(int screenX, int screenY, out uint entityId)` | Icon picking; entity 0 is valid, so `TryGetIconAtPosition` distinguishes it from an empty pixel |
| `uint GetCustomShapeAtPosition(int screenX, int screenY)` | Custom shape picking |
| `void UpdateHoveredHandle(int mouseX, int mouseY)` | Hover state for the gizmo highlight |
| `void ShowIcon(float3 position, IconType icon, float3 direction, uint entityId)` / `HideIcon` / `ClearIcons` | Viewport icons |
| `static double Time` / `DeltaTime` / `long FramesRendered` | Renderer clock and completed frame count |
| `bool InputReady` | Input context is created |

Events: `Close`, `InputContextCreated`, `FrameAvailable`.

### Threading

`RenderPipeline.SyncLock` is a `System.Threading.Lock` field and serialises access to the GPU state. The editor runs the renderer on a dedicated thread (`RunEmbedded`) while the simulation ticks on the Avalonia UI thread; the player runs the window/render loop on the main thread and the simulation on a background task. Systems' `Render` callbacks execute on the render thread, and `SDFRenderSystem` writes its prepared DTOs there. Do not create or dispose GPU resources from `Update` without taking `SyncLock`.

Picking code must call `RequestIdReadback()` before reading `ObjectIDs`, `HandleIds`, `IconIds` or `CustomShapeIds`, and check `HasIdReadback`: until the first request the arrays are the zero-initialised ones, which resolve to entity/gizmo 0.

### Frame data

Every frame the pipeline calls `boundWorld.CallRender()`. `SDFRenderSystem` implements that callback and fills three public static structures:

| Member | Contents |
| --- | --- |
| `SDFRenderSystem.PreparedWorldDTO` | Camera, environment, sky, fog, wind and post settings |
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
- `reflectionCutoff` is a per-pixel roughness threshold: above it the reflection kernel traces nothing and adds nothing.

## TextureSystem

`DivisionEngine.Systems.TextureSystem` packs every project texture into one flat GPU buffer plus a metadata table.

| Member | Purpose |
| --- | --- |
| `uint[]? AllTextureData` | All mip levels, texture after texture |
| `TextureMetadata[]? AllTextureMetadata` | Resolution, buffer offset, mip count, cubemap layout |
| `event Action? UpdatedTextureData` / `StartedLoadingTextureData` | Buffer lifecycle; the renderer rebuilds its GPU buffer on `UpdatedTextureData` |
| `float TextureLoadProgress` | 0-1 progress while decoding |
| `int LastLoadedTextureCount` / `LastLoadedTextureBufferSize` | Result of the last load |
| `void MarkDirty()` | Request a full reload (used by **Edit → Reload Textures**); requests are coalesced and started on the render thread |
| `Task LoadAllTexturesAsync()` | Decode, mip-generate and pack in parallel |
| `int GetTextureMetadataIndex(string assetId)` | Index into `AllTextureMetadata`, `-1` if unloaded |
| `void FreeCPUTextureData()` | Release the CPU copy after upload |
| `int InstallTestTexture(...)` / `int[] InstallTestTextures(...)` / `ClearTestTextures()` | Deterministic test textures |

Texture import settings come from the asset metadata: `Sampling` (`Point`, `Bilinear`), `TextureType` (`Texture2D`, `Texture3D`, `Cubemap`), `MaxMipmap` (0-16, forced to 1 for cubemaps) and `CubemapLayout` (`None`, `Equirectangular`, `Cross`, `VerticalCross`). See [Materials and Textures](Materials-and-Textures).

Terrain has an equivalent `TerrainSystem` surface: `AllTerrainData`, `AllTerrainMetadata`, `AllTerrainChunkInfo`, `DataVersion`/`ChunkInfoVersion`, `UpdatedTerrainData`, `ConsumeTerrainUploads`, `TryGetTerrainMetadata(entityId)` and `GetTerrainMetadataIndex(entityId)`. See [Terrain System](Terrain-System).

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

- `[Shader]` marks a struct; plain fields become uniform values in the `DivisionParams` constant buffer, `[ShaderResource]` fields become UAVs/SRVs in declaration order (UAVs from `u0`, SRVs from `t0`).
- `[Kernel(x, y, z)]` marks a `void Execute(uint3 id)` method as the entry point; `(8,8,1)` becomes `[numthreads(8,8,1)]`. Every kernel of a struct is compiled as its own entry point.
- The shader source file is tracked automatically through `[Shader]`'s caller-path capture; pass an explicit path with `[Shader("Shaders/MyShader.cs")]` when the file moves. `[Shader(GenerateDescriptor = false)]` keeps a struct on the runtime translator only.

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

The engine's own post-process and SDF shaders are built this way. They are not registered for third-party replacement: a new pipeline stage or a new primitive type requires changing the engine's internal shader and `SDFRenderSystem`. The supported extension point for image effects is the custom post-process system, which is also built from `[Shader]` structs and is described on [Custom Post-Process Effects](Custom-Post-Process-Effects).

## Editor overlays

`DivisionEngine.Rendering.Handles` draws world-space lines, circles, wire spheres, boxes and bounds that are rasterised into the frame and picked by the editor:

```csharp
Handles.DrawLine(entityId, start, end, ColorPalette.Lime, thickness: 2f);
Handles.DrawWireCircle(entityId, center, radius, ColorPalette.Orange);
Handles.DrawWireSphere(entityId, center, radius, ColorPalette.Cyan);
Handles.DrawBounds(entityId, center, size, ColorPalette.Cyan);
Handles.Clear();
```

The editor grid belongs to the same overlay: `RenderPipeline.ShowGrid(plane, cellSize)` / `HideGrid()` draw a full-screen analytic grid that is depth-tested against the SDF pass. `RenderPipeline.ShowHandles`/`HideHandles` control the built-in translate/rotate/scale gizmo, `RenderPipeline.ShowBoundingBoxes` draws a wire box around every finite SDF object, and `ShowIcon` places a camera/light/speaker icon at a world position for the World and Environment windows.

## Debug views

`RenderPipeline.DebugMode` names 0-9. The exact SDF shader also implements 11-18, and the CLI passes any integer through `--debug-mode`:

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
| 10 | Clipmap level; implemented by the voxel shader only (see below) |
| 11 | Per-pixel roughness |
| 12 | Material flags (R reflection, G refraction, B traced) |
| 13 | Reflection cutoff mask (white = above cutoff, green = traced) |
| 14 | Terrain layer weights (R ground, G cliff, B snow) |
| 15 | Terrain masks (R steepness, G altitude, B normal.y) |
| 16 | Refraction diagnostics (R path length, G transmitted luminance, B valid fraction) |
| 17 | Grass mask (1 blade, 0.5 terrain, 0 sky) |
| 18 | Grass placement (R density, G height up the blade, B blade height) |

Debug views replace the colour target, skip the resolve/denoise/post stages, and are shown linearly. Modes 4 and 16 are written by `ExecuteRefraction`, which runs last and therefore has the complete step and transmission totals; mode 10 has no branch in the exact shader, so `--cli shot --debug-mode 10` only produces a clipmap-level image with `--voxel`.

## Test and capture hooks

For deterministic tools:

- `RenderPipeline.DeterministicCapture` disables checkerboard rendering and the temporal jitter; `RenderFixedFrames` then produces the same pixels every run.
- `SampleCountOverride`, `FrameCountOverride`, `CheckerboardOverride`, `VoxelModeOverride`, `VoxelResolutionOverride` override render settings without touching user settings. `VoxelRenderingEnabled`, `VoxelGridResolution` and `VoxelUpdateCellBudget` are the resolved values the frame uses.
- `DenoiseChannelDebug` selects reflection (1), refraction (2) or base (3) output.
- `CtssSerEnabled` toggles the CTSS sub-pixel edge reconstruction stage (on by default).
- `ShowBoundingBoxes` draws the wire bounding box of every finite SDF object as an editor overlay.
- `ForceCenteredSampling` is a no-op kept for existing call sites: every mode samples the pixel centre now.
- `CompileOptimizedSdfShader` opts into the background optimized SDF compile; the editor maps it to **Optimize SDF Shader In Background** (default off). `DIVISION_SDF_SHADER_OPT=1` and `DIVISION_SDF_SHADER_OD=1` override it per run.
- `RenderSingleFrame`, `RenderFixedFrames` and `Benchmark` are the same entry points the CLI uses.

See [Division CLI](Division-CLI) for the commands built on these hooks.
