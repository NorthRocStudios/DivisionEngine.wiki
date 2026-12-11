This page is a **design note for a feature that is not implemented yet**. Nothing
described here exists in the current renderer: there is no per-object reflection
cache, no cache scheduler and no `ExecuteReflectionCache` kernel. The text records
the design, the tradeoffs and the order the work should happen in, so it can be
reviewed before any of it is built. The reflection path that ships today is on
[Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

The question: can a reflective SDF object own a texture that is constantly updated,
with each pixel looking up what its reflection should be, roughly the way Lumen
caches and updates lighting asynchronously?

Yes. The engine already has the two pieces that make it practical: persistent GPU
textures that survive between frames (`RenderPipeline` owns the denoise history that
way), and a reflection kernel that can shade a hit (`ExecuteReflection`). The missing
piece is a place to put a per-object cache and a scheduler that spends a small,
bounded number of rays per frame filling it.

The first two phases are deliberately small enough to land incrementally; phase 3 is
a different project.

## Why a cache helps

The current path traces one stochastic GGX ray per primary sample per frame and
relies on a screen-space A-Trous filter plus temporal reprojection to hide the noise.
That is the right answer for mirror-like surfaces: a single ray hits exactly what the
pixel needs.

It is a poor answer for rough surfaces:

- A wide lobe needs many samples to converge, but only one is traced.
- The screen-space filter can only average neighbours that the G-buffer says belong to
  the same surface. A rough reflection seen at a grazing angle reads the wrong screen
  pixels, so the filter either blurs detail or leaves the residual that reads as shimmer.
- The temporal filter can average over time, but the reflection direction is view
  dependent: camera motion changes the lobe every frame.

A cache changes the question from "trace the perfect ray for this pixel this frame" to
"remember what this part of the object reflects and refine it over time". That is
fundamentally cheaper for rough surfaces, and it is view independent.

## Two caches, one scheduler

### Phase 1: per-object radiance probe (recommended first)

The simplest cache that fits this renderer is an **environment probe per reflective
object**: a small cubemap (or a packed set of six faces) captured from the object's
bounds centre, refreshed one face at a time.

- One probe per reflective object, 32-64 px per face.
- Faces are packed into slices of a `RWTexture3D<float4>` (the renderer has
  `RWTexture2D`/`RWTexture3D`, not texture arrays or cube resources). Slice
  `objectCacheIndex * 6 + face` is one face.
- Each frame, the scheduler picks one face of one object and traces a small grid of
  directions from the object's bounds centre. The trace is the same work the reflection
  kernel already does: march `WorldSDF`, shade the hit with the primary material path,
  sample the sky on a miss.
- At shading time, a rough reflection samples the probe by direction, with a roughness
  LOD (a forward-difference blur, or simply the mip of a tiny chain). Mirror reflections
  keep the existing per-pixel ray and denoiser.

The probe is a centre-of-object approximation. For a compact convex object it is visually
convincing; for a long object or a concave one the parallax error shows. That is why the
probe is only used above a roughness threshold (for example `roughness > 0.15`), where the
lobe is wider than the parallax error, and why phase 2 exists.

Update budget: one 64x64 face per frame per scheduled object is 4096 rays, about one
pixel's worth of work for a 64x64 image, and an object's six faces refresh in six
scheduled frames. With 16 reflective objects and a round-robin queue, every object still
refreshes once every 96 frames; at 60 fps that is 1.6 s, which is fine for a soft
reflection but visibly lazy for a fast-moving light. Prioritise the objects whose
reflection is visible and whose cache is oldest (an LRU/visible score).

Memory: 64x64x6 float4 per object = 393 KB. Sixteen reflective objects is 6.3 MB, which is
small next to the terrain height buffers already resident.

### Phase 2: per-object surface cache

The probe's weakness is parallax. The next step is a **surface cache**: a 2D atlas per
object where each texel represents a patch of the object's surface, not a direction.

- Parameterise the surface with triplanar projection from the object's local AABB (the
  same `TriplanarWeights` the material path uses). Store three atlases, or one atlas with
  the dominant axis chosen per texel plus a small seam blend.
- Each texel stores the incoming reflection radiance for that surface patch, averaged
  over a few directions.
- At shading time a pixel converts its world position to the object's local space, looks
  up its texel, and uses the cached radiance. This has no centre-of-object parallax error
  and works for concave objects as long as the atlas resolution is enough.
- Updating one texel means tracing from the corresponding surface point. A tile scheduler
  (for example 8x8 texels of one object per frame) bounds the cost the same way the probe
  scheduler does.

The cost is the atlas parameterisation and seam handling. It is the right long-term
answer for "each reflective object stores a texture that is constantly updated".

### Phase 3: SVOGI

A screen-space or object-space cache is not global illumination. Bounce light from the
cache back into the scene needs a voxel representation of the scene, radiance injection,
and a cone-traced gather. That is the Lumen/SVOGI path and is a separate renderer, not an
increment on this one. It is a transition for rough reflections, not a replacement for the
exact mirror path.

## Invalidation

A cache that is not invalidated is worse than no cache, because stale radiance is
convincing. Invalidate or partially invalidate when:

- the object's transform changes (probe position or surface parameterisation moves);
- a light's transform, colour or intensity changes;
- geometry is added, removed, or transformed (a cheap scene hash: object count plus each
  object's position/rotation/scale/type);
- the object's material changes (roughness, metallic, albedo, textures);
- the environment changes (sky type, HDRI, exposure).

Transform and light changes can be handled by a short "fade the cache back in" window
rather than a full clear, which avoids a visible pop. Geometry changes can bump a global
`sceneVersion`; every cache entry stores the version it was built for and is dropped on a
mismatch.

Moving objects are the hard case. A probe that moves with the object has to be
re-rendered; a surface cache can be translated with the object but its contents become
stale as the object sees a different world. The first version should simply not cache
moving objects.

## How it would fit the current pipeline

1. `SDFObjectDTO` gains `reflectionCacheSlice` (-1 when the object has no cache) and a
   `cacheVersion`.
2. `RenderPipeline` owns the atlas, the per-object queue, and the scene-version counter.
   It already builds the per-frame DTO buffer; the slice index travels with it.
3. A new kernel in `SDFShader3D` (`ExecuteReflectionCache`) traces one face/tile. Keeping
   it a separate kernel is important: the primary kernel must not grow another inlined
   trace graph (see the shader-pass notes in `CONTRIBUTING.md`). It can share `ShadeHit`,
   `WorldSDF` and `GetSkyColor`, and it compiles in parallel with the existing kernels.
4. `TraceReflection` chooses the cache or a traced ray by roughness. Below the threshold
   the existing ray, Halton sequence and temporal denoiser stay exactly as they are.
5. The Environment window can expose a "Cached Reflections" toggle next to the existing
   tools while the feature is experimental.

## Why this is worth doing after, not instead of, the sampling work

The sampler that ships today (a per-pixel rotated Halton sequence, temporal
accumulation, firefly rejection) is the fallback for every surface the cache does not
cover, and it is what makes the mirror path usable today. A cache on top of an unstable
sampler just caches noise. The order is:

1. Stable, low-sample traced reflections (done).
2. Probe cache for rough reflections.
3. Surface cache for objects where the probe's parallax shows.
4. SVOGI, if the budget ever allows it.

## Open questions

- Should the probe include the object itself? Excluding it avoids self-reflection but
  loses the object's contribution to its own rough lobe.
- One probe per object, or one per material? Shared materials on distant objects could
  share a cache, but the probe is object-space, so probably per object.
- The atlas needs a free-list and a size cap; what happens when the cap is reached?
  The safe answer is to fall back to traced reflections for the uncached objects.
