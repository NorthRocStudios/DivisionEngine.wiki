Division Engine is a compute-driven SDF renderer. Scene data lives in ECS components, `SDFRenderSystem` converts it into GPU data transfer objects every frame, and a C# shader struct compiled to HLSL traces the scene with Direct3D 11. OpenGL is used only to present the finished frame.

## Modes

| Mode | Used by | Behavior |
| --- | --- | --- |
| Windowed | Player | `RenderPipeline.Run` creates a Silk.NET window and presents with OpenGL |
| Embedded | Editor | `RunEmbedded` renders on a `DivisionEmbeddedRenderer` thread; the host copies frames into Avalonia |
| Offscreen | CLI | `RenderSingleFrame`, `RenderFixedFrames` and `Benchmark` return pixel buffers directly |

There is one `RenderPipeline.Instance` per process. GPU access is serialised by `RenderPipeline.SyncLock` (a `Lock` field); the render loop and the simulation loop run on different threads in both hosts.

## Frame flow

1. **Check the device** - a lost device is recovered, and the frame is skipped if there is no compute context or no bound world.
2. **Compile/select the shader** - `EnsureShaderReady` starts the translation and D3DCompile work for `SDFShader3D` (or `VoxelSDFShader3D` with `ShaderFlags.OptimizationLevel3`) on a worker thread. The editor keeps presenting the previous frame while it runs; headless renders wait. A cold compile can take minutes.
3. **Run render systems** - `boundWorld.CallRender()` invokes every `SystemBase.Render`, including `SDFRenderSystem`, which fills `PreparedWorldDTO`, `PreparedSDFObjectsDTO` and `PreparedLightsDTO`. An exception drops the frame. This runs even while the large shader is still compiling, so later frames already have data.
4. **Read the DTOs** - if there are no SDF objects, the frame is skipped entirely (not even sky is drawn).
5. **Resolve the camera** - `FindPostProcessCamera` picks the first camera that carries `PostProcessing`, falling back to the first camera. It runs before targets are sized because it also decides whether the denoiser targets are needed this frame.
6. **Size targets** - colour, the CTSS edge mask plus its SRV copy, depth/normals, primary hit positions, object IDs, handle/icon/custom-shape IDs, material/reflection/refraction targets, ping-pong filter targets, temporal history and the resolve target. Targets are reused between frames and recreated when the viewport changes; the denoiser-only targets are released while denoising is off.
7. **Upload** - object and light structured buffers, the world buffer, textures (rebuilt when `TextureSystem` raises its update event), terrain buffers (rebuilt or streamed incrementally) and the fixed 5-tap denoise kernel.
8. **Dispatch** - with voxel rendering on, the pipeline first streams the clipmap; if no level is ready the frame falls through to the exact path, otherwise it dispatches `VoxelSDFShader3D.Execute`. An exact frame dispatches up to five kernels of `SDFShader3D`: `ExecuteEdge` when the camera uses CTSS, `Execute`, `ExecuteSer` when CTSS is on, then `ExecuteReflection` and `ExecuteRefraction`.
9. **Resolve and denoise** - the unified denoiser filters the reflection and refraction channels, optional temporal accumulation blends them over frames, then the resolve pass recombines the channels and applies ACES.
10. **Post-process** - built-in chain: depth of field, FXAA, blur, colour correction (HSL plus the four curves), lens distortion, bloom, chromatic aberration and vignette. The camera's [custom post-process effects](Custom-Post-Process-Effects) run after that chain.
11. **Overlays** - the editor grid, transform gizmos and optional SDF bounding boxes, custom shapes and viewport icons are rasterised into the colour target.
12. **Read back / present** - `Pixels` and `DepthNormalPixels` are copied every frame. The editor ID buffers are only copied when `RequestIdReadback()` was called (offscreen renders always read them), and `HasIdReadback` reports whether they are current. The frame is then presented to OpenGL or copied to the host.

## Shader kernels

The exact renderer is one `[Shader]` struct, `SDFShader3D`, with five kernels. The split is what keeps compile time workable: D3DCompiler cost grows superlinearly with the inlined size of a kernel's call graph, and adding a second primary-trace call site to `Execute` raised its compile time from roughly two minutes to over twelve. Separating the work lets each kernel compile on its own, in parallel with the others.

| Kernel | Owns | Reads | Writes |
| --- | --- | --- | --- |
| `Execute` | Primary ray: march, material, direct light, AO, sky, debug views; the 2x2 grid on CTSS edge pixels | world, objects, lights, textures, terrain, `edgeMaskRead` | `outputTexture`, `depthNormals`, `materialBuffer`, `entityIdBuffer`, `primaryPosition` |
| `ExecuteReflection` | Reflection bounces off the primary hit (stochastic, denoised) | the G-buffer the primary wrote | `reflectionTexture` |
| `ExecuteRefraction` | Transmission through glass to the surface behind it | the G-buffer the primary wrote | `refractionTexture` |
| `ExecuteEdge` | CTSS: cone-traces each pixel and reconstructs the sub-pixel silhouette crossing it | world, objects | `edgeMaskWrite` (coverage, screen-space edge direction, depth) |
| `ExecuteSer` | CTSS: sub-pixel edge reconstruction for internal edges | the G-buffer the primary wrote, world, objects, lights | `outputTexture` |

The two secondary kernels rebuild the primary hit from `depthNormals`, `entityIdBuffer`, `materialBuffer` and `primaryPosition` instead of re-marching the scene, which is what keeps the extra dispatches cheap. Bit 8 of `materialBuffer.z` records whether the reflection kernel has a ray to trace, and `primaryPosition.w` carries the pixel's raymarch step count for debug mode 4.

A compute shader can bind at most eight UAVs. `SDFShader3D` uses all eight, so another output means folding two channels together or moving a pass. Every helper a kernel calls is inlined into it, which is why the reflection and refraction traces stay in their own kernels rather than in `Execute`.

## How the scene is evaluated

Every `SDFObjectDTO` carries a shape type, transform, bounding sphere, material values and effect flags. The shader:

1. Transforms the ray into each object's local space (inverse rotation, reciprocal scale).
2. Rejects objects whose bounding sphere the ray misses.
3. Evaluates the primitive or fractal distance and takes the hard minimum across objects.
4. Steps the ray by that distance, biased by `SDFMaterial.stepBias` and the minimum scale.
5. Repeats until it hits the surface, exhausts `maxRaySteps`, or exits the world. An accepted hit is refined by bisection so the shading point does not drift with the pixel footprint.

Terrain objects use a separate path: the height field is sampled from a packed GPU buffer with LOD selection, Hermite or bilinear reconstruction, and a heightfield distance estimate. Planes and terrain are never bounding-sphere culled.

Normals are finite differences of the closest object's distance field. Terrain normals come from the analytic slopes stored in its heightmap samples. Fractals and non-uniformly scaled objects use conservative distance estimates, so their normals, shadows and AO are approximations.

## Shading

The exact path shades with a Cook-Torrance microfacet BRDF:

- GGX distribution, Smith geometry and Schlick Fresnel; metallic/dielectric F0 precomputed on the CPU.
- Directional, point and area lights; area lights use the minimal tangent cone search.
- Shadow styles per object: hard, soft, colored (glass tint) and caustic.
- Ambient occlusion from the second-closest object, shaped by material range/falloff.
- Environment ambient from `Environment.skyColor` and `ambientStrength`.
- Sky types solid, gradient, HDRI and procedural atmosphere/clouds.
- Reflections and refractions traced as secondary rays, with per-object budget and absorption.
- Terrain grass: when a terrain material has `grassEnabled`, the raymarched path includes the terrain's blade field, so blades appear in primary hits, reflections and (with `grassCastShadows`) shadows.

A `VolumetricFog` component is gathered into the world DTO, but no shader consumes those fields yet, so fog is not rendered.

Materials, lights and post effects each have a page:

- [Materials and Textures](Materials-and-Textures)
- [Lighting and Environment](Lighting-and-Environment)
- [Cameras and Post Processing](Cameras-and-Post-Processing)

## Reflections, refractions and denoising

The exact pass writes three linear targets:

- **Base** - direct light, ambient and first-hit shading.
- **Reflection** - stochastic reflection radiance.
- **Refraction** - refracted light.

A material G-buffer (roughness, metallic, effect flags, reflection weight) lets the unified denoiser filter only the noisy channels with edge-aware A-Trous passes. It also tells the reflection kernel whether the pixel has a ray to trace: bit 1 is the reflection flag, bit 2 the refraction flag, bit 4 marks that the exact path split the channels, and bit 8 that a reflection ray will be traced. Temporal accumulation reprojects the secondary channels through the previous camera and rejects history when depth, normal, object or roughness changes. The resolve pass adds the filtered channels back and tonemaps.

This is why a full GGX BRDF is affordable at one stochastic reflection ray per sample. The algorithm, settings and measured results are on [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

## Anti-aliasing

- **FXAA** runs as a post pass.
- **CTSS** is the default mode on a camera and runs inside the exact SDF pass in three stages. `ExecuteEdge` cone-traces every pixel and writes a coverage value plus a screen-space edge direction. `Execute` then shades a 2x2 subpixel grid on pixels the reconstructed silhouette crosses (coverage below 0.998) and one centre sample everywhere else. `ExecuteSer` blends a second, crease-placed sample into fully covered pixels to antialias internal edges. `RenderPipeline.CtssSerEnabled` (and `--no-ser` in the CLI) toggles the third stage for A/B comparisons.
- CTSS falls back to one sample per pixel for the iterated fractals and for non-uniformly scaled objects, whose distance estimators are not Eikonal.
- The voxel clipmap does not support CTSS.

See [Cone-Traced Supersampling](Cone-Traced-Supersampling).

## Custom post-process effects

Projects can add their own image effects without rebuilding the engine. An effect is a `[Shader]` struct marked `[CustomPostProcess]` plus an ECS component derived from `CustomPostProcessComponent`, both compiled through the normal project script pipeline. The renderer gathers the enabled effect components on the render camera, sorts them by `sortOrder` (then the attribute's `Order`, then display name), and runs each one after the built-in post chain, reading the previous result and writing into the swap target.

Custom effects do not run while a debug view is active, and only the camera that owns the `PostProcessing` component renders them. The shader contract, component fields, editing workflow and verification command are on [Custom Post-Process Effects](Custom-Post-Process-Effects).

## Voxel clipmap path

When `EngineSettings.VoxelSdfRendering` is on (or `--voxel` is passed), the scene is baked into four nested toroidal grids and rays trace the trilinearly reconstructed "de-voxelized" surface instead of the exact SDF. Bakes are incremental, asynchronous and budgeted per frame; static scenes queue no work. The path trades exactness and some material features for faster tracing at high object counts.

The toggle is live: the next frame uses the other path. Voxel shaders are deliberately not precompiled, because the de-voxelization shader compiles at `OptimizationLevel3` and can take minutes; `DIVISION_VOXEL_SHADER_SKIP_OPT=1` builds it unoptimized instead. See [Voxel SDF Rendering](Voxel-SDF-Rendering).

## Checkerboard rendering

With `EngineSettings.CheckerboardRendering` on (the default), the SDF kernel dispatches half the pixels per frame in a checkerboard pattern: `pixel.x = 2 * localX + (framePass ^ (y & 1))`, so one x parity is refreshed on even rows and the other on odd rows, and the phase flips every frame. Each pixel is therefore refreshed every second frame, and the half that is not dispatched keeps the previous frame's values in the reused colour target. This is why the editor can render at interactive rates with expensive shading.

Deterministic captures disable it: `--fixed-frame` sets `RenderPipeline.DeterministicCapture`, and `--no-checkerboard` does the same. `RenderPipeline.CheckerboardOverride` forces either state without touching settings.

## Shader compilation and cache

Shaders are C# `[Shader]` structs translated to HLSL and compiled with D3DCompile at `cs_5_0`. Each kernel of a multi-kernel struct is compiled as its own entry point, in parallel. Compilation is the dominant first-run cost:

- The exact SDF shader is compiled first as the fast variant (`ShaderFlags.SkipOptimization`) when a frame needs it, on a worker thread, so the editor never blocks on it. The optimized variant is only built when **Optimize SDF Shader In Background** is enabled (it is off by default, because that build is minutes of CPU and several GB of D3DCompiler memory); `DIVISION_SDF_SHADER_OPT=1` compiles the optimized variant directly, and `DIVISION_SDF_SHADER_OD=1` keeps the fast one.
- `DIVISION_SHADER_HLSL_OVERRIDE=SDFShader3D=<file.hlsl>` renders a dumped HLSL file instead of the translated shader, which is how a shader refactor is A/B'd against the previous output. The file must declare the same kernels and resources; `--cli compute compile --hlsl <dir>` writes compatible dumps.
- Compiled bytecode is cached in `%LocalAppData%\DivisionEngine\ShaderCache`, one `.dxbc` file per kernel, keyed by the compiler assembly version, shader type name, kernel name, D3DCompile flags and the HLSL source.
- The editor precompiles shaders in the background after the first frame when **Precompile Shaders In Background** is on. The voxel shaders and the exact SDF shader are excluded from that preload, because the renderer owns their compile order.
- **Edit → Reload All Shaders** recompiles every shader on worker threads and only drops the renderer's compiled shaders once the pass finishes, so a failed shader does not interrupt the current frame.
- **Edit → Clear Shader Cache and Recompile** deletes the on-disk bytecode, drops the in-memory shaders and re-runs the cold-start path, which is the only way to measure a real cold compile after the cache has warmed up.
- `DIVISION_DISABLE_SHADER_CACHE=1` forces recompiles.

A cold cache prints a warning because the first frame can take minutes and otherwise looks like a hang.

## Debug views

`RenderPipeline.CurrentDebugMode` switches the shader output and skips tonemapping and post-processing. `DebugMode` itself names values 0-9; the shader also implements 11-18, and the CLI passes any integer through `--debug-mode`:

| Value | View | Kernel |
| --- | --- | --- |
| 0 | Shaded | `Execute` |
| 1 | Depth | `Execute` |
| 2 | World normals | `Execute` |
| 3 | Object ID | `Execute` |
| 4 | Ray steps (primary + secondary) | `ExecuteRefraction` |
| 5 | Shadows | `Execute` |
| 6 | BRDF | `Execute` |
| 7 | Specular | `Execute` |
| 8 | Diffuse | `Execute` |
| 9 | Mip levels | `Execute` |
| 10 | Clipmap level (voxel path only; the exact shader has no branch) | `VoxelSDFShader3D.Execute` |
| 11 | Per-pixel roughness | `Execute` |
| 12 | Material flags (R reflection, G refraction, B traced) | `Execute` |
| 13 | Reflection cutoff mask | `Execute` |
| 14 | Terrain layer weights (R ground, G cliff, B snow) | `Execute` |
| 15 | Terrain masks (R steepness, G altitude, B normal.y) | `Execute` |
| 16 | Refraction diagnostics (path length, transmitted luminance, valid fraction) | `ExecuteRefraction` |
| 17 | Grass mask | `Execute` |
| 18 | Grass placement (R density, G height up the blade, B blade height) | `Execute` |

Modes 4 and 16 live in `ExecuteRefraction` because that kernel runs last and therefore has the complete per-pixel step and transmission totals. See [Division CLI](Division-CLI) for `--debug-mode`.

## Limits

- Direct3D 11 is required; OpenGL is presentation only.
- Every object near a ray is evaluated per ray step; object count and ray steps dominate cost.
- The built-in post chain and scene evaluation are engine-internal. Custom post-process effects are the supported extension point; a new pipeline stage or a new primitive type still requires editing the engine's shaders and `SDFRenderSystem`.
- The voxel path supports a subset of materials and lighting and does not have the non-finite guards of the exact path.
- An empty world renders nothing; there is no default sky-only frame.
- Bloom is not deterministic across GPUs.
- Fog and the `VolumetricFog` fields in the world DTO are not consumed by any shader yet.

See [Rendering API](Rendering-API) for the public renderer surface and [Engine Architecture](Engine-Architecture) for where rendering sits in the frame loop.
