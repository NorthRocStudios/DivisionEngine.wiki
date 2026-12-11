Division Engine can render the same scene through either the exact SDF or a
world-stable voxel clipmap. Flip the **Voxel SDF (Preview)** toggle in the main
toolbar (or enable **Voxel SDF Rendering** in the Settings window) to switch live;
the next frame uses the other path. The regular ray-marched path is unchanged and
remains the default; voxel rendering is **off by default** (settings written by
older builds are migrated to off once, through the `SettingsVersion` key).

The voxel shaders are deliberately **not** precompiled by the editor's background
shader preload. They are the largest shaders in the engine (the de-voxelization
shader is built with `ShaderFlags.OptimizationLevel3` and can take several
minutes), so they compile lazily on the first frame where the voxel path is
actually enabled. A normal editor session never pays that cost;
`DIVISION_VOXEL_SHADER_SKIP_OPT=1` builds them unoptimized for inspection.

## Settings

| Setting | Default | Range | Effect |
| --- | --- | --- | --- |
| Voxel SDF Rendering | off | on/off | Use the clipmap instead of the exact SDF; toggling is live |
| Voxel Grid Resolution | 96 | 32-128 | Grid points along each axis of every level |
| Voxel Update Budget (Mcells) | 2 Mcells | 0.1-8 Mcells | Maximum newly baked cells processed per frame while streaming |

Cell size follows the resolution: `0.15 × 96 / resolution × 2^level`, so the four
levels use 0.15, 0.3, 0.6 and 1.2 world units per cell at the default 96. Because
every level stores the same number of cells, the world extent each level covers is
fixed: the active window is `resolution` cells wide, so its half-extent is
`cellSize × resolution / 2` (7.2 units for level 0 at any legal resolution), and
each coarser level doubles it.

## Clipmap structure

The voxel path combines the de-voxelization approach from [Ray Tracing of Signed
Distance Function Grids](https://jcgt.org/published/0011/03/06/paper-lowres.pdf)
with the nested-grid LOD idea from Hoppe's [Geometry
Clipmaps](https://hhoppe.com/geomclipmap.pdf), the same structure Mike Turitzin
describes in his engine video:

- Four nested levels use power-of-two cell sizes. Each level is a
  `resolution × resolution × resolution` block of one 3D atlas whose Z axis is
  `resolution × 4` (the four levels stacked along Z), and it is addressed
  toroidally by **absolute world cell index**, so moving the camera changes only
  which window is active, not where the voxels are. A sub-cell camera move does not
  shift or rebake anything; the active window only moves when the camera crosses a
  cell boundary.
- Rendering trilinearly reconstructs the de-voxelized surface and blends adjacent
  levels across a transition band of two cells at the level's outer edge. The
  level is chosen from camera distance (the thresholds above); normals are
  computed analytically from the trilinear patch. Marching steps are shortened to
  0.72x the interpolated distance because trilinear reconstruction can overestimate
  the true distance.
- Updates are incremental and asynchronous. A moving camera only queues the six
  axis-aligned slabs newly exposed around the already-baked box; a moved SDF
  object only queues the cells its old and new bounds touch, at every level. The
  queue is drained under the per-frame cell budget so streaming does not turn into
  a full rebake on every frame. The very first voxel update primes all four levels
  in one pass, ignoring the budget, so the first voxel frame is fully populated.
- A static scene queues no work at all. After the prime, a fast camera can outrun
  the finer levels: each level's ready region is the intersection of the previous
  ready box and the new active window, and the shader falls back to a coarser
  level, or to the exact SDF, until the new slabs arrive.
- Rays that leave every ready level fall back to the exact scene SDF, which keeps
  infinite planes and distant terrain correct.
- A changed terrain `DataVersion` or a resolution change forces a full rebake.

The clipmap is a pragmatic middle ground between a dense grid and a full sparse
voxel octree. An SVO would remove more empty storage, but dynamic node updates,
neighbour stitching, and GPU pointer traversal are substantially more complex;
the toroidal regular grids already give world stability, incremental updates,
and LOD with a much smaller implementation surface. Each level is stored as a
regular grid; there is no sparse brick allocation.

`RenderPipeline.VoxelClipmap` exposes the live renderer for diagnostics:
`Resolution`, `Levels`, `BakeCount`, `LastBakedCells`, `LastJobCount`,
`PendingJobCount`, `ReadyLevelCount`, `TotalCells` and `LastUpdateMilliseconds`.

## What the voxel shader supports

The voxel path is a preview of the same scene, not a second exact renderer:

- Materials sample albedo, metallic and roughness textures with triplanar
  mapping. Texture normal maps, displacement and emission are not applied.
- Directional and point lights use the same microfacet BRDF as the exact path,
  with soft shadow rays. Area lights are approximated as point lights, so their
  penumbra shape is lost, and the per-object shadow style (hard/soft/colored/
  caustic) is ignored in favour of one soft shadow test.
- Ambient occlusion is not evaluated per object, so contact darkening is missing.
- Reflections are mirror bounces (up to three) weighted by Fresnel rather than a
  GGX lobe, so rough metal reflects a sharp image at reduced strength. Above a
  material's `reflectionCutoff` the shader samples the sky instead of tracing.
- Refraction traces through one glass body to the surface behind it, with the
  same Beer-Lambert absorption as the exact path; nested or overlapping glass is
  not re-entered and caustic shadowing is not reproduced.
- Terrain grass is not raymarched as blades. Where the shader evaluates the exact
  terrain field (the fallback path outside the ready levels) it inflates the ground
  by a shell that follows the material's grass density and distance fade, and
  grass-enabled terrain is tinted with the material's grass colours.
- Sky types solid, gradient and HDRI are supported; the procedural atmosphere and
  clouds fall back to the gradient sky.
- CTSS and the exact path's non-finite-radiance guards are not implemented, so
  the voxel path can differ from the exact one on pathological inputs. It also
  does not split reflection and refraction radiance: the whole shaded colour goes
  through the reflection channel, which the shared resolve pass tonemaps.

Increase **Voxel Grid Resolution** for finer cells (at the cost of memory and
initial bake time), and tune **Voxel Update Budget** for faster or gentler
streaming.

Command-line tests:

```bash
# Static stability, sub-cell stability, cell-boundary streaming, object edits,
# teleport recovery, exact/voxel image validity and that the two paths differ
DivisionEngine.Editor.exe --cli voxeltest

# Lower clipmap resolution (32-128, default 96)
DivisionEngine.Editor.exe --cli voxeltest --resolution 48

# One deterministic voxel screenshot
DivisionEngine.Editor.exe --cli shot --voxel --fixed-frame 2 --out voxel.png

# Colour each pixel by the clipmap level that supplied its hit surface
DivisionEngine.Editor.exe --cli shot --voxel --debug-mode 10 --fixed-frame 2 --out levels.png

# Compare static or moving-camera performance against the exact path
DivisionEngine.Editor.exe --cli bench --voxel --move 0.4 --frames 60
DivisionEngine.Editor.exe --cli bench --no-voxel --move 0.4 --frames 60
```
