Terrains are height fields evaluated directly inside the SDF raymarcher. The terrain
solid's surface is `y = height(x, z)`, so it has no triangle edges, its normals come
from the analytic gradient, and it can be intersected with every other SDF in the
scene. A terrain sample stores height **and** both slope components plus a ridge value,
which is what makes the cubic reconstruction and the shading cheap.

## Terrain Settings

`SDFTerrain` is created from the Add menu as **Terrain**. Its fields are grouped into
foldouts in the Properties window:

| Field | Default | Meaning |
| --- | --- | --- |
| `infinite` | false | Stream an endless quadtree around the camera instead of baking one fixed map |
| `size` | 500 | Half extent of a fixed terrain in world units, 16–8192 (ignored when infinite) |
| `height` | 70 | Height Scale, 1–4000: world height of the base noise |
| `terrainScale` | 1 | Terrain Scale, 0.1–50: horizontal world scale; it divides the base frequency so features stretch over more ground |
| `seed` | 0 | Random seed, 0–100000; shifts the base-height and erosion noise domains. 0 is the unshifted original terrain |
| `heightOctaves` | 3 | Octaves of the base gradient noise, 1–10 |
| `heightLacunarity` | 2 | Frequency multiplier between octaves, 1.1–4 |
| `heightGain` | 0.1 | Persistence: amplitude multiplier between octaves, 0.02–0.9 |
| `heightCurve` | identity ramp | Remaps the normalized 0–1 height after erosion; the slope is remapped with it |
| `interpolation` | `Hermite` | `Bilinear` or `Hermite` reconstruction between heightmap texels |
| `heightmapSize` | 1024 | Texels per side of a fixed terrain's heightmap, 32–4096 |
| `levels` | 9 | Quadtree LOD levels, 2–10 |
| `chunksPerLevel` | 3 | Chunks per side of each LOD level, 3–9 (rounded up to an odd grid) |
| `chunkResolution` | 128 | Texels per side of a streamed chunk, excluding the 1-texel apron, 16–256 |
| `chunkSize` | 40 | World size of a level-0 chunk in metres, 4–256 |
| `bakeThreads` | 4 | Maximum background CPU bake jobs, 1–16; used only on the CPU fallback path |
| `chunksPerFrame` | 6 | Maximum streamed chunks baked and uploaded per frame, 1–32 |
| `smoothStartDistance` | 0 | Distance from the camera where the outer rings start smoothing to sea level; 0 never smooths |
| `erosion` | true | Apply the procedural erosion filter while baking |
| `erosionStrength` | 0.22 | Scales all gully octaves, 0–1 |
| `erosionGullyWeight` | 0.5 | 0 sharpens peaks, 1 produces full gullies, 0–1 |
| `erosionDetail` | 1.5 | Overall erosion detail; higher restricts it to steeper slopes, 0.1–6 |
| `erosionScale` | 0.15 | Horizontal scale of the erosion in height-function units, 0.02–1 |
| `erosionOctaves` | 5 | Number of erosion octaves, 1–10 |
| `erosionLacunarity` | 2 | Frequency multiplier between erosion octaves, 1.1–4 |
| `erosionGain` | 0.5 | Amplitude multiplier between erosion octaves, 0.1–0.9 |
| `erosionCellScale` | 0.7 | Phacelle cell size relative to the gully width, 0.2–2 |
| `erosionNormalization` | 0.5 | How aggressively the stripe magnitude is normalized, 0–1 |

`frequency` (default 0.0015) is hidden: it is the legacy world-to-height-function scale
that `terrainScale` multiplies, and it is kept so scenes authored before Terrain Scale
exist produce the same landscape. The `ridgeBlend`, `ridgeWeight` and `edgeFalloff`
fields are still serialized and still change the rebake hash, but the current height and
shading functions do not read them.

The default world ships a fixed terrain (`size` 2000, `height` 45) with a terrain
material and shadows; create a new terrain and enable **Infinite** to stream one that
follows the camera.

`TerrainSystem` skips a terrain entity whose `Enabled` component is off: its heightmap or
streamed chunks are released and re-enabling it bakes from scratch, exactly like a newly
added terrain. An entity without an `Enabled` component counts as enabled.

## Procedural Erosion

The base height is a gradient-noise FBM with its octave count, lacunarity and
persistence exposed as `heightOctaves` (default 3), `heightLacunarity` (2) and
`heightGain` (0.1). `height` sets the vertical world scale, `terrainScale` the
horizontal one, and `seed` shifts the noise domains so each seed generates a different
landscape. `Noised` also returns analytic derivatives, which the reconstruction and
shading reuse. On top of the base height the terrain applies **Rune Skovbo Johansen's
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

`heightCurve` runs after the erosion filter, remapping the normalized height and its
slopes, so it reshapes valleys and plateaus without touching the noise or the gully
parameters. An identity ramp leaves the terrain unchanged.

The technique is a *filter*, not a simulation: every point is evaluated in isolation,
so it is trivially parallel and chunked, which is exactly what the infinite terrain
needs. The filter is MPL-2.0 licensed; the attribution lives at the top of
`DivisionEngine.Core/Rendering/Terrain/TerrainRendering.cs`. It derives from Clay
John's and Fewes' earlier Shadertoys.

## Heightmap Reconstruction

Each texel stores `(height, dH/dx, dH/dz, ridge)`. During the bake the stored slope
channels are low-pass filtered with a 3×3 box (`TerrainChunkBaker.SmoothSlopes`), which
keeps the heights and silhouettes untouched but stops erosion detail at the texel
Nyquist from showing up as a comb of normal discontinuities at grazing angles.
`SDFTerrain.interpolation` selects how those samples are reconstructed:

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
Catmull-Rom **0.0071**. Hermite is ~19x more accurate than bilinear while fetching four
texels instead of the 16 the Catmull-Rom kernel reads.

## Fixed and Infinite Terrains

`SDFTerrain.infinite` selects the mode:

- **Fixed** (`infinite = false`) bakes one heightmap whenever the component or its
  transform changes, on the GPU when a compute context exists and on the CPU otherwise.
  The height field is clipped to a square prism, so the sides read as a layered rock
  cross-section instead of an infinitely thin sheet. The map resolution and filtering
  mode are configurable, so a small Hermite map can look smoother than a much larger
  bilinear one.
- **Infinite** (`infinite = true`) streams a quadtree cut of heightmap chunks around
  the camera the render window is actually showing: the free-flying **editor camera**
  while editing (and while a play session is paused, when the editor camera is
  re-activated), and the **gameplay camera** during play mode or in a player build.
  When several gameplay cameras exist the one with `Player` controls is preferred. Each
  LOD level is a square grid of world-aligned chunks; a chunk always occupies the same
  storage slot, so moving the camera only replaces the chunks that enter the grid (no
  buffer shifting). Every slot carries the identity of the chunk it holds, so a stale
  slot is detected and never sampled. The LOD ring is chosen from camera distance with
  power-of-two chunk sizes, biased by the camera's height above the terrain so aerial
  views get a coarser ring.

Streamed chunks are baked in one batched GPU dispatch per frame, up to
`chunksPerFrame` chunks, with a single readback; when there is no compute context or a
GPU bake fails, background tasks bake them on the CPU instead (at most `bakeThreads` × 2
in flight). Either way the new data is uploaded through ranged `UpdateSubresource` patches,
so streaming never rebuilds the whole heightmap buffer. A chunk that has not arrived yet
falls back to the next coarser level; outside every loaded ring a flat sea-level plane
keeps the world solid.

The outer-ring fade is off by default (`smoothStartDistance` 0). When it is set, the
rings smooth toward sea level from that distance out to the edge of the streamed area
so the clipmap does not end in a visible cliff. The fade is a circle centred on the same
camera-following LOD anchor, and the GPU metadata is refreshed every frame, so the fade
recenters as the camera moves rather than staying at its initial position. The same
fade applies to both interpolation modes.

Terrain also participates in **its own shadows and ambient occlusion**. The engine's
AO approximates occlusion with the second-closest object, which by design cannot
occlude an object with itself; a height field needs self-occlusion most of all. The
terrain therefore marches its own SDF in the shadow ray (with a larger ray bias to
avoid acne) and derives an ambient self-occlusion term from the baked ridge map
(creases shadowed, ridges exposed). Without these two terms eroded mountains read as
flat and washed out regardless of the heightmap detail.

On this machine the default 81-chunk quadtree (9 levels, 3×3 chunks per level,
128-texel chunks, 40 m level-0 chunks) streamed in 14 frames over about **0.38 s** on
the GPU bake path (`terrain stream`; the CPU path is the fallback), and the plain
single-chunk CPU and GPU bakes agree to within **0.001 m** (maximum height difference
0.00095 m in `terrain gputest`; the seeded, height-curve and batch cases pass the same
0.005 m per-texel gate, with the batch path reaching 0.0034 m). The GPU-side layout and
LOD fallback are exercised by a CPU mirror of the sampler in the terrain tests.

## CLI

```bash
# Shape options shared by image, preview, bench, unit, gputest, shot, textures and
# glass: --terrain-size --terrain-height --terrain-scale --terrain-seed
# --terrain-octaves --terrain-lacunarity --terrain-persistence --terrain-curve-power
# --terrain-frequency --no-erosion

# Height/ridge/erosion reference images and a CPU ray-marched preview (no GPU needed)
DivisionEngine.Editor.exe --cli terrain image --out artifacts/terrain-images --size 768
DivisionEngine.Editor.exe --cli terrain preview --out terrain-preview.png --grid 1024

# Unit checks: height bounds, seed and terrain scale, base-noise controls, height
# curve (including rebake and serialization), Hermite/bilinear reconstruction, chunk
# seams, quadtree slots, LOD fallback, layer masks, material metadata, legacy palette
DivisionEngine.Editor.exe --cli terrain unit

# GPU bake against the CPU bake (plain, seeded/scaled, curved and batch path)
DivisionEngine.Editor.exe --cli terrain gputest --chunk 64

# CPU bake throughput (reports ms per texel and chunks per second as JSON)
DivisionEngine.Editor.exe --cli terrain bench --chunk 96 --iterations 3

# Deterministic terrain capture. Infinite captures pre-warm the quadtree first so
# screenshots are fully streamed; --no-prewarm captures mid-streaming instead, and
# --diagnostics prints the GPU metadata, chunk table and sampled heights. Material
# options: --textures procedural|flat|none, --legacy-material, --no-normal-maps,
# --no-roughness-maps, --ground-tiling, --cliff-tiling, --snow-tiling,
# --cliff-start, --cliff-end, --snow-start, --snow-end.
DivisionEngine.Editor.exe --cli terrain shot --fixed-frame 3 --out terrain-fixed.png
DivisionEngine.Editor.exe --cli terrain shot --infinite --fixed-frame 3 --out terrain-infinite.png
DivisionEngine.Editor.exe --cli terrain shot --interpolation bilinear --heightmap-size 32 --out terrain-bilinear.png
DivisionEngine.Editor.exe --cli terrain shot --interpolation hermite --heightmap-size 32 --out terrain-hermite.png

# Terrain texture lab: layer weights/masks, tiling, normals, tint fallback and the
# procedural ground/cliff/snow textures, with numeric layer checks
DivisionEngine.Editor.exe --cli terrain textures --width 640 --height 360 --out artifacts/terrain-textures

# Glass/refraction lab: a refractive sphere over the terrain must transmit it
DivisionEngine.Editor.exe --cli terrain glass --glass-radius 0.16 --glass-roughness 0.03

# Grass: CPU blade-field checks plus GPU renders and a CPU reference march
DivisionEngine.Editor.exe --cli terrain grass --cpu-only
DivisionEngine.Editor.exe --cli terrain grass --width 960 --height 540
DivisionEngine.Editor.exe --cli terrain shot --grass --fixed-frame 3 --out terrain-grass.png

# Stream an infinite terrain on the GPU and check convergence, chunk identity and
# the Smooth Start setting
DivisionEngine.Editor.exe --cli terrain stream --levels 9 --chunks-per-level 3
DivisionEngine.Editor.exe --cli terrain stream --terrain-smooth 600

# Capture a loaded project world or the untouched default world
DivisionEngine.Editor.exe --cli terrain project --project <dir> --out project.png --frames 3
DivisionEngine.Editor.exe --cli terrain project --project <dir> --grass-defaults --no-denoise
DivisionEngine.Editor.exe --cli terrain default --out default.png --frames 3
```

`terrain textures` generates deterministic, seamless 256x256 albedo/normal/roughness
maps for the three layers in `TerrainTextureLab` (no project or asset files needed) and
writes the debug views and close-ups alongside them. It checks that the layer weights
reach the GPU and stay normalized, that cliffs follow steepness and snow follows
altitude while avoiding cliffs, that each layer samples its own albedo and roughness
map, that tiling a texture over half the world distance doubles the repeats, and that
flat textures render like the tint fallback.

`terrain glass` places a refractive sphere above the terrain, raised `--glass-clearance` ×
its radius over the sampled ground point. It renders with and without the sphere, then
checks that the covered pixels carry a real fraction of the terrain's luminance instead
of going black, keep the terrain's green-dominant colour and surface detail, and that an
absorption tint shifts the colour without turning the sphere opaque. Options: `--glass-ior`
(1.5), `--glass-ray-steps` (196), `--glass-box` for an opaque box behind the glass,
`--glass-slab` with `--glass-slab-size x,y,z`, and `--glass-absorb-tint r,g,b,a`.

`terrain grass` runs the blade field on the CPU, renders a ground-level scene with and
without grass, and compares the result with a CPU march of the reference technique.
`--cpu-only` skips the GPU work and `--no-reference` skips the reference march. The
grass shape and appearance options mirror the material fields (`--grass-height`,
`--grass-spacing`, `--grass-width`, `--grass-radius`, `--grass-wind`,
`--grass-height-variation`, `--grass-height-scale`, `--grass-color-blend`,
`--grass-curve-power`, `--grass-slope-start`, `--grass-slope-end`, `--grass-shadows`);
`--eye-height`, `--look-distance` and `--fov` frame the capture.

`terrain stream` bakes the whole quadtree on the GPU and exits non-zero unless every
chunk arrives, the CPU bake was not needed, the streamed chunks equal the single-chunk
GPU bake, and `Smooth Start` reaches the metadata and fades as configured.

`terrain project` loads the world from `--project`, warms texture loading, optionally
overrides `Refractions` (`--refraction-steps`, `--refraction-absorption`) or applies the
current grass defaults to every terrain material (`--grass-defaults` enables grass,
`--no-grass` disables it), and captures a deterministic frame. `terrain default` does the
same for the untouched default world. Both accept `--spp`, `--voxel`,
`--voxel-resolution`, `--denoise-channel`, `--seed`, `--debug-mode`, `--no-denoise`,
`--pos`/`--look` and `--fov`.

The capture commands accept `--debug-mode`: 14 shows terrain layer weights (ground,
cliff, snow), 15 the terrain masks (steepness, altitude, normal.y), 17 the grass mask
(1 blade, 0.5 terrain, 0 sky) and 18 grass placement (density, height fraction).

Measured unit-test results: all 28 terrain checks pass; bilinear reconstruction error
0.0897 vs cubic Hermite 0.0048 and Catmull-Rom 0.0071; adjacent chunk seams match
exactly; the sampled fixed terrain matches the analytic height field to 0.000 m (mean)
with no missing samples. `terrain gputest` adds the CPU/GPU comparison: the plain bake
differs by at most 0.00095 m, and the seeded, height-curve and batch cases all pass the
0.005 m per-texel mismatch gate. The `stream` command adds five checks (quadtree
convergence, GPU batch equality, Smooth Start metadata and fade, and restreaming after a
height-curve edit).

## Terrain material

A terrain's surface is shaded by **SDFTerrainMaterial** instead of `SDFMaterial`. It
blends three layers - ground, cliff and snow - each with its own albedo, normal and
roughness maps, colour, tiling, normal strength and roughness. No splat map is needed:
the weights come from the baked surface itself, so the cliff layer fades in as the
surface normal tilts away from vertical (`cliffStart`..`cliffEnd`) and the snow layer
fades in with altitude (`snowStart`..`snowEnd`), keeping only `snowOnCliff` of itself on
steep faces; `snowSlopeStart` is where the slope term starts rising from that fraction
toward full coverage, which it reaches at normal.y 0.95. A
layer with no texture assigned falls back to its `...Color`, so an untextured terrain
still shades with the three-tone palette. A terrain with a legacy `SDFMaterial` (or no
material at all) uses the classic palette and never grows grass.

| Layer | Maps | Colour (default) | Tiling | Normal strength | Roughness |
| --- | --- | --- | --- | --- | --- |
| Ground | `groundAlbedoMap`, `groundNormalMap`, `groundRoughnessMap` | `groundColor` (0.26, 0.30, 0.12) | `groundTiling` 12 | `groundNormalStrength` 1 | `groundRoughness` 0.92 |
| Cliff | `cliffAlbedoMap`, `cliffNormalMap`, `cliffRoughnessMap` | `cliffColor` (0.30, 0.30, 0.31) | `cliffTiling` 9 | `cliffNormalStrength` 1 | `cliffRoughness` 0.85 |
| Snow | `snowAlbedoMap`, `snowNormalMap`, `snowRoughnessMap` | `snowColor` (0.93, 0.95, 0.98) | `snowTiling` 7 | `snowNormalStrength` 0.8 | `snowRoughness` 0.45 |

| Mask / detail field | Default | Meaning |
| --- | --- | --- |
| `cliffStart` / `cliffEnd` | 0.15 / 0.40 | Steepness (1 - normal.y) where the cliff layer starts / is fully blended in |
| `cliffStrataScale` | 1 | Vertical scale of the cliff projection; higher makes strata thinner |
| `snowStart` / `snowEnd` | 0.62 / 0.82 | Altitude where snow starts / is fully blended in |
| `snowOnCliff` | 0.25 | Fraction of snow that still sticks to fully steep faces |
| `snowSlopeStart` | 0.45 | normal.y where the slope term starts rising from the `snowOnCliff` fraction; it reaches full coverage at normal.y 0.95 |
| `macroVariation` | 0.3 | Low-frequency albedo variation that breaks up texture repetition |
| `macroScale` | 140 | World units covered by one macro variation blob |

Tiling is in world units per texture repeat, and the maps are sampled with a mip chosen
from the pixel's world footprint, so a layer keeps its detail at a distance. The material
has no splat map and no per-layer blend controls beyond the masks above.

For tests and captures that have no project assets, `TerrainTextureLab` generates a
deterministic seamless 256x256 albedo, normal and roughness map for each layer, and the
`terrain textures` command renders and checks them; see [CLI](#cli).

## Grass

`SDFTerrainMaterial` can also grow **procedural grass blades** (the `Grass` foldout,
`grassEnabled`, off by default because it is the most expensive terrain feature). A blade
is generated inside the terrain's distance field, so the raymarched surface really has
blades on it, and the shading gives each blade its own normal, an outward tilt,
translucency (light through the tips, so back-lit blades glow instead of turning black)
and a dark-root-to-pale-tip colour gradient. Blade height varies across the field through
`grassHeightVariation`, `grassHeightScale` and `grassHeightCurve`, so a field grows in
taller and shorter patches instead of reading as a lawn.

Blades sway along the world's `Environment.windDirection`; the material supplies the tip
offset (`grassWindStrength`, as a fraction of the blade height), the gust speed
(`grassWindSpeed`) and the world distance between gust crests (`grassWindScale`). A slow
gust, a faster ripple and a per-blade flutter phase keep neighbouring blades from moving
in lockstep. Wind is the only external force on the blades: the field does not bend
around characters or props.

Two blade shapes share the same field: **Crescent** (the default) is the broad curved blade
from MonterMan's "grass field with blades" (`dd2cWh`), which is what the field is verified
against; **Ribbon** is a thin tapered strip that packs into a denser grid but reads as a needle
up close.

Grass follows the same layer weights as the material and thins out between `grassSlopeStart`
and `grassSlopeEnd` (surface normal.y), so a hillside turns into bare rock across several metres
instead of on a hard line; `grassOnCliff` / `grassOnSnow` keep a fraction on the extremes. It
fades out with distance (`grassRadius`, starting at 75% of the radius), and blades that are
closer together than a pixel blend their shading into the ground layer they grow on, so the
far field dissolves into the terrain rather than turning into moire. Their colour keeps the
grass palette to `grassRadius` unless `grassDistanceColorBlend` is raised, which dissolves the
outer field into the ground albedo. `grassCastShadows` optionally lets the blades take part in
the terrain's shadow march.

| Setting | Default | Meaning |
| --- | --- | --- |
| `grassEnabled` | off | Grow blades on the ground layer |
| `grassBladeShape` | Crescent | Crescent (broad, reference) or Ribbon (thin tapered strip) |
| `grassSpacing` | 0.22 | World distance between blades (smaller = denser) |
| `grassHeight` | 0.9 | Blade height in world units |
| `grassBladeWidth` | 0.05 | Ribbon only: blade width |
| `grassBladeThickness` | 0.005 | Blade thickness across its flat side |
| `grassRadius` | 45 | Distance from the camera where grass fades out (0 = no cutoff); the fade starts at 75% of the radius |
| `grassColorA` / `grassColorB` | (0.09, 0.18, 0.045) / (0.20, 0.21, 0.075) | Fresh and old grass colours |
| `grassColorScale` | 24 | World units per colour variation blob |
| `grassSheen` | 0.05 | Grazing-angle sheen of the field |
| `grassOcclusion` | 0.45 | Light at the base of a blade relative to its tip |
| `grassTranslucency` | 0.45 | Light the blades transmit: an ambient gain on back-lit blades, so they glow instead of going black |
| `grassClumpTurn` | 0.6 | How strongly neighbouring blades share an orientation |
| `grassWindStrength` / `grassWindSpeed` / `grassWindScale` | 0.18 / 1.6 / 22 | Tip offset as a fraction of the blade height, gust speed, world units between gusts |
| `grassSlopeStart` / `grassSlopeEnd` | 0.92 / 0.66 | normal.y where grass starts thinning / is gone |
| `grassOnCliff` / `grassOnSnow` | 0 / 0.15 | Fraction of grass that survives on cliffs / under snow |
| `grassHeightVariation` | 0.9 | How much blade height varies across the field; 0 gives every blade the same height |
| `grassHeightScale` | 12 | World units covered by one height variation blob |
| `grassHeightCurve` | identity ramp | Remaps the normalized patch height, so the curve can favour tall or short patches |
| `grassDistanceColorBlend` | 0 | Blend distant blades' colour into the ground albedo at the field edge; 0 keeps the grass colours to `grassRadius` |
| `grassCastShadows` | off | Let the blades cast shadows (darker ground under the field, more expensive) |

Every blade shares one fixed 3×3-cell neighbour window, so there is no window-size
setting: a blade is a little wider than its cell and the window keeps the distance field a
lower bound. The bake clamps a few combinations on its way to the shader: blade thickness
is capped at half the blade width, and spacing is raised to at least 1.5× the width, so a
saved material cannot describe a rod in a cell too small for it.

