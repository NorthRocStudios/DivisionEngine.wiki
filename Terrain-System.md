Terrains are height fields evaluated directly inside the SDF raymarcher. The terrain
solid's surface is `y = height(x, z)`, so it has no triangle edges, its normals come
from the analytic gradient, and it can be intersected with every other SDF in the
scene. A terrain sample stores height **and** both slope components, which is what
makes the cubic reconstruction and the shading cheap.

## Procedural Erosion

The base height is a three-octave gradient-noise FBM (the `noised` field also returns
analytic derivatives). On top of it, the terrain applies **Rune Skovbo Johansen's
"Advanced Terrain Erosion Filter"** — the stacked faded gully technique from
[the Shadertoy](https://www.shadertoy.com/view/wXcfWn) and
[the video](https://www.youtube.com/watch?v=r4V21_uUK8Y)
([blog post](https://blog.runevision.com/2026/03/fast-and-gorgeous-erosion-filter.html)).
It layers directional Phacelle-noise gullies over the slope field, octave by octave,
and masks each new octave by the previous one, so the result has branching drainage
networks, crisp interlocking ridges and creases, and a ridge map that can be used for
drainage/vegetation shading. Only Rune's scale-independent parameters are exposed
(erosion strength, gully weight, detail, scale, octaves, lacunarity, gain, cell scale,
normalization).

The technique is a *filter*, not a simulation: every point is evaluated in isolation,
so it is trivially parallel and chunked, which is exactly what the infinite terrain
needs. The filter is MPL-2.0 licensed; the attribution lives at the top of
`DivisionEngine.Core/Rendering/Terrain/TerrainRendering.cs`. It derives from Clay
John's and Fewes' earlier Shadertoys.

## Heightmap Reconstruction

Each texel stores `(height, dH/dx, dH/dz, ridge)`. `SDFTerrain.interpolation`
selects how those samples are reconstructed:

- **Hermite** (default) uses the tensor-product cubic Hermite patch from R. Bán and
  G. Valasek, *Hermite interpolation of heightmaps* (Eurographics 2022 poster).
  The stored analytic slopes are the Hermite tangents, so a sample reads only four
  texels while producing a C1 surface with exact analytic normals and smooth
  silhouettes.
- **Bilinear** uses the bilinear patch itself for both height and shading. Its
  normal is the **exact gradient of the bilinear reconstruction**, not the stored
  analytic slopes: the slopes describe the pre-filtered source surface, so reusing
  them would light a deliberately faceted terrain as if it were smooth. The result
  is the expected flat, rectangular look.

Reconstruction error against the source function (mean absolute height error over a
sweep of random sample positions): bilinear **0.0897**, cubic Hermite **0.0048**,
Catmull-Rom **0.0071**. Hermite is ~19x more accurate than bilinear at half the fetch
footprint of the 16-texel Catmull-Rom kernel.

## Fixed and Infinite Terrains

`SDFTerrain.infinite` selects the mode:

- **Fixed** (`infinite = false`) bakes one heightmap on the GPU whenever the component
  changes. The height field is clipped to a square prism, so the sides read as a
  layered rock cross-section instead of an infinitely thin sheet. The map resolution
  and filtering mode are configurable, so a 512-texel map with cubic reconstruction
  is smooth where a 2048-texel bilinear map used to show facets.
- **Infinite** (`infinite = true`) streams a quadtree cut of heightmap chunks around
  the camera the render window is actually showing: the free-flying **editor camera**
  while editing (and while a play session is paused, when the editor camera is
  re-activated), and the **gameplay (main) camera** during play mode or in a player
  build. Each LOD level is a square grid of world-aligned chunks; a chunk always
  occupies the same storage slot, so moving the camera only replaces the chunks that
  enter the grid (no buffer shifting). Every slot carries the identity of the chunk it
  holds, so a stale slot is detected and never sampled. The LOD ring is chosen from
  camera distance with power-of-two chunk sizes.

Chunks are baked on background worker threads (`bakeThreads`) and uploaded at most
`chunksPerFrame` per frame through ranged `UpdateSubresource` patches, so streaming
never rebuilds the whole heightmap buffer. A chunk that has not arrived yet falls back
to the next coarser level; outside every loaded ring a flat sea-level plane keeps the
world solid, and the outermost ring fades to it so the clipmap never ends in a cliff.
The fade is a circle centred on the same camera-following LOD anchor, and the GPU
metadata is refreshed every frame, so the fade recenters as the camera moves rather
than staying at its initial position. The same fade applies to both interpolation
modes.

Terrain also participates in **its own shadows and ambient occlusion**. The engine's
AO approximates occlusion with the second-closest object, which by design cannot
occlude an object with itself; a height field needs self-occlusion most of all. The
terrain therefore marches its own SDF in the shadow ray (with a larger ray bias to
avoid acne) and derives an ambient self-occlusion term from the baked ridge map
(creases shadowed, ridges exposed). Without these two terms eroded mountains read as
flat and washed out regardless of the heightmap detail.

On this machine the full 200-chunk quadtree (8 levels, 24 m level-0 chunks, 80-texel
chunks) streams in about **1.4 s** on four bake threads, and the CPU and GPU heightmap
bakes agree to within **0.001 m**. The GPU-side layout and LOD fallback are exercised
by a CPU mirror of the sampler in the terrain tests.

## CLI

```bash
# Height-field/erosion reference images and a ray-marched preview (no GPU needed)
DivisionEngine.Editor.exe --cli terrain image --out terrain-images
DivisionEngine.Editor.exe --cli terrain preview --out terrain.png --grid 1024

# Unit checks: height bounds, Hermite accuracy/continuity, chunk seams,
# quadtree slot stability, buffer sampling and LOD fallback
DivisionEngine.Editor.exe --cli terrain unit

# Compare the GPU bake shader against the CPU bake
DivisionEngine.Editor.exe --cli terrain gputest --chunk 64

# CPU bake throughput
DivisionEngine.Editor.exe --cli terrain bench --chunk 96

# Deterministic terrain capture (fixed or streaming quadtree). Infinite captures
# pre-warm the quadtree first so screenshots are fully streamed; pass --no-prewarm
# to capture mid-streaming instead. --diagnostics prints the GPU metadata, chunk
# table and sampled heights.
DivisionEngine.Editor.exe --cli terrain shot --fixed-frame 3 --out terrain-fixed.png
DivisionEngine.Editor.exe --cli terrain shot --infinite --fixed-frame 3 --out terrain-infinite.png
# Compare the two reconstruction modes on a deliberately coarse heightmap
DivisionEngine.Editor.exe --cli terrain shot --interpolation bilinear --heightmap-size 32 --out terrain-bilinear.png
DivisionEngine.Editor.exe --cli terrain shot --interpolation hermite --heightmap-size 32 --out terrain-hermite.png
```

Measured unit-test results: all 14 terrain checks pass; bilinear reconstruction
error 0.0897 vs cubic Hermite 0.0048 and Catmull-Rom 0.0071; adjacent chunk seams
match exactly; the GPU bake differs from the CPU bake by at most 0.00095 m; the
sampled fixed terrain matches the analytic height field to 0.000 m (mean) with no
missing samples.

Terrains are exposed through the **SDFTerrain** component (bounds, height, frequency,
filtering, erosion and quadtree settings) and appear in the Add menu as
**Terrain**. The default world ships a fixed terrain; create a new terrain and enable
**Infinite** to stream one that follows the camera.

## Limitations

- Infinite terrain LOD rings currently switch levels without geometric blending, so a
  very distant ring boundary can show a small step in the silhouette. The LOD distance
  also includes the camera's height above the terrain, so an aerial camera selects a
  coarser ring than its XZ offset alone would suggest.
- At grazing aerial angles the finest LOD rings can show fine comb-like shading in the
  reconstructed surface. The Hermite patch itself is C1 (including the Z-slope field,
  which is interpolated with the Hermite value basis in X); the remaining combing is
  most visible where LOD rings meet and is still being investigated.
- The infinite quadtree is a camera-centred cut with fixed power-of-two rings rather
  than a per-node screen-space error metric; occlusion culling and a sparse node set
  are future work.
- Terrain overhangs and caves are not supported by a height field; the planned 3D
  overhang work in the Trello board would need an additional volume layer.
- Non-uniform terrain scaling and pitch/roll rotation are not handled specially; use
  uniform scale and yaw-only rotation.
- The terrain sampler is inlined into the raymarcher, so the optimized SDF shader
  takes several minutes to compile. The renderer compiles a fast variant on a worker
  thread first and renders immediately, then compiles the optimized variant in the
  background and swaps it in when ready; both are cached afterwards. Set
  `DIVISION_SDF_SHADER_OD=1` to skip the background optimized pass while iterating.
- Self-shadowing and self-occlusion are terrain-specific; other objects still use the
  engine's existing second-object AO approximation and do not self-shadow.
