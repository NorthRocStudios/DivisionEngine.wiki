Division Engine is a compute-driven SDF renderer. Scene data lives in ECS components, `SDFRenderSystem` converts it into GPU data transfer objects every frame, and a C# shader struct compiled to HLSL traces the scene with Direct3D 11. OpenGL is used only to present the finished frame.

## Modes

| Mode | Used by | Behavior |
| --- | --- | --- |
| Windowed | Player | `RenderPipeline.Run` creates a Silk.NET window and presents with OpenGL |
| Embedded | Editor | `RunEmbedded` renders on a `DivisionEmbeddedRenderer` thread; the host copies frames into Avalonia |
| Offscreen | CLI | `RenderSingleFrame`, `RenderFixedFrames` and `Benchmark` return pixel buffers directly |

There is one `RenderPipeline.Instance` per process. GPU access is serialised by `RenderPipeline.SyncLock`; the render loop and the simulation loop run on different threads in both hosts.

## Frame flow

1. **Check the device** - a lost device is recovered, and the frame is skipped if the world is unbound.
2. **Compile/select the shader** - `SDFShader3D` for the exact path, `VoxelSDFShader3D` for the clipmap. A cold compile can take minutes; the editor keeps rendering the fast variant while the optimized one builds.
3. **Run render systems** - `boundWorld.CallRender()` invokes every `SystemBase.Render`, including `SDFRenderSystem`, which fills `PreparedWorldDTO`, `PreparedSDFObjectsDTO` and `PreparedLightsDTO`. An exception drops the frame.
4. **Read the DTOs** - if there are no SDF objects, the frame is skipped entirely (not even sky is drawn).
5. **Size targets** - colour, CTSS edge mask, depth/normals, object IDs, handle/icon IDs, material/reflection/refraction targets, ping-pong denoise targets and history.
6. **Upload** - object and light buffers, the world buffer, textures (when dirty), terrain buffers, and the fixed 5-tap denoise kernel.
7. **Dispatch** - CTSS edge classification first when enabled, then the SDF kernel (or the voxel kernel).
8. **Denoise and resolve** - unified denoiser, optional temporal accumulation, then the resolve pass that recombines channels and applies ACES.
9. **Post-process** - DOF, FXAA, blur, HSL grading, bloom, chromatic aberration and vignette.
10. **Overlays** - editor handles, custom shapes and icons are rasterised into the colour target.
11. **Read back / present** - `Pixels`, `DepthNormalPixels`, `ObjectIDs` and overlay ID buffers are read into public arrays; the frame is presented to OpenGL or copied to the host.

The render targets are reused between frames and resized when the viewport changes.

## How the scene is evaluated

Every `SDFObjectDTO` carries a shape type, transform, bounding sphere, material values and effect flags. The shader:

1. Transforms the ray into each object's local space (inverse rotation, reciprocal scale).
2. Rejects objects whose bounding sphere the ray misses.
3. Evaluates the primitive or fractal distance and takes the hard minimum across objects.
4. Steps the ray by that distance, biased by `SDFMaterial.stepBias` and the minimum scale.
5. Repeats until it hits the surface, exhausts `maxRaySteps`, or exits the world.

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
- Optional volumetric fog with Henyey-Greenstein phase.
- Reflections and refractions traced as secondary rays, with per-object budget and absorption.

Materials, lights and post effects each have a page:

- [Materials and Textures](Materials-and-Textures)
- [Lighting and Environment](Lighting-and-Environment)
- [Cameras and Post Processing](Cameras-and-Post-Processing)

## Reflections, refractions and denoising

The exact pass writes three linear targets:

- **Base** - direct light, ambient and first-hit shading.
- **Reflection** - stochastic reflection radiance.
- **Refraction** - refracted light.

A material G-buffer (roughness, metallic, effect flags, reflection weight) lets the unified denoiser filter only the noisy channels with edge-aware A-Trous passes. Temporal accumulation reprojects the secondary channels through the previous camera and rejects history when depth, normal, object or roughness changes. The resolve pass adds the filtered channels back and tonemaps.

This is why a full GGX BRDF is affordable at one stochastic reflection ray per sample. The algorithm, settings and measured results are on [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

## Anti-aliasing

- **FXAA** runs as a post pass.
- **CTSS** runs inside the SDF pass, tracing a cone for the primary ray, classifying edge pixels in a small separate kernel and taking a 2×2 subpixel grid only on detected edges. It falls back to one sample for fractals and non-uniform scale.
- The voxel clipmap does not support CTSS.

See [Cone-Traced Supersampling](Cone-Traced-Supersampling).

## Voxel clipmap path

When `EngineSettings.VoxelSdfRendering` is on (or `--voxel` is passed), the scene is baked into four nested toroidal grids and rays trace the trilinearly reconstructed "de-voxelized" surface instead of the exact SDF. Bakes are incremental, asynchronous and budgeted per frame; static scenes queue no work. The path trades exactness and some material features for faster tracing at high object counts. See [Voxel SDF Rendering](Voxel-SDF-Rendering).

The toggle is live: the next frame uses the other path. Voxel shaders are deliberately not precompiled, because the de-voxelization shader can take minutes.

## Checkerboard rendering

With `EngineSettings.CheckerboardRendering` on (the default), the SDF kernel dispatches half the pixels per frame and reconstructs the other half from the previous frame. This is why the editor can render at interactive rates with multiple samples and expensive shading. Deterministic CLI captures disable it unless `--no-checkerboard` is passed.

## Shader compilation and cache

Shaders are C# `[Shader]` structs translated to HLSL and compiled with D3DCompile (shader model 5.0). Compilation is the dominant first-run cost:

- The SDF shader is compiled twice: a fast unoptimized variant first, then an optimized variant in the background. The optimized variant is swapped in when ready.
- Compiled bytecode is cached in `%LocalAppData%\DivisionEngine\ShaderCache`, keyed by assembly version, shader, kernel, flags and HLSL hash.
- The editor precompiles shaders in the background after the first frame when **Precompile Shaders In Background** is on.
- **Edit → Reload All Shaders** drops the cache and rebuilds; a failed rebuild keeps the previous bytecode.
- `DIVISION_DISABLE_SHADER_CACHE=1` forces recompiles; `DIVISION_SDF_SHADER_OD=1` skips the optimized SDF pass.

A cold cache prints a warning because the first frame can take minutes and otherwise looks like a hang.

## Debug views

`RenderPipeline.CurrentDebugMode` switches the shader output to depth, normals, object IDs, ray steps, shadows, BRDF components or mip levels. The SDF shader also handles values 11–13 for per-pixel roughness, material flags and reflection-cutoff masks. The CLI exposes them through `--debug-mode`; see [Division CLI](Division-CLI).

## Limits

- Direct3D 11 is required; OpenGL is presentation only.
- Every object is evaluated per ray step for every ray; object count and ray steps dominate cost.
- The post chain and scene evaluation are engine-internal. There is no public post-effect plugin stage, and adding a primitive requires editing `SDFRenderSystem` and the shader.
- The voxel path supports a subset of materials and lighting and does not have the non-finite guards of the exact path.
- An empty world renders nothing; there is no default sky-only frame.
- Bloom is not deterministic across GPUs.

See [Rendering API](Rendering-API) for the public renderer surface and [Engine Architecture](Engine-Architecture) for where rendering sits in the frame loop.
