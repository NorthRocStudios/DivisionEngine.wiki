The exact SDF path supports **cone-traced supersampling**, an SDF-specific
anti-aliasing technique from [Cone-Traced Supersampling for Signed Distance Field
Rendering](https://cim.mcgill.ca/~derek/files/publication-files/chubarau-zhao-rao-nowrouzezahrai-kry-cone-traced-supersampling-with-subpixel-edge-reconstruction-ieee-trans-vis-comput-graph-2024.pdf).
Instead of casting a grid of extra rays for every pixel, CTSS traces the primary
ray as a cone whose base covers the pixel. The cone classifies each pixel by how
much of its footprint the surface covers; only pixels a silhouette crosses get the
2x2 subpixel grid, and a final stage reconstructs the internal edges that a cone
cannot see. The extra shading is concentrated on geometric edges.

## Three stages

CTSS runs as three kernels of the exact SDF shader rather than inside the primary
trace. The split exists for compile time: adding a second primary-trace call site
to `Execute` raised its compile time from roughly 111 seconds to over 12 minutes,
while the same work as separate kernels compiles in parallel with it.

1. **Edge classification** - `ExecuteEdge` cone-traces every pixel. It follows the
   front-most hit group until the cone leaves the surface or is fully occluded,
   takes the group's deepest point as a local surface plane, and evaluates the
   covered fraction of the pixel square with the paper's 6x6 half-plane mask. It
   writes `(coverage, edgeDirection.x, edgeDirection.y, depth)` into the edge mask;
   coverage 1 means the pixel needs no antialiasing. Objects whose distance
   estimators are not Eikonal never get a reconstructed silhouette and are written
   as coverage 1, so they keep the ordinary single-sample trace.
2. **Primary 2x2 shading on silhouette-crossing pixels** - `Execute` reads the
   mask as an SRV. A pixel with coverage below 0.998 is shaded with the four
   quadrant centres of the pixel (the 4x-SSAA pattern) and averaged; every other
   pixel takes one centre sample. The coverage value is used as a classifier, not
   as a blend weight: the four samples provide the actual antialiasing.
3. **Sub-pixel edge reconstruction (SER)** - `ExecuteSer` runs over fully covered
   pixels and finds internal creases the cone could not split. It compares the
   surface normal measured over the pixel footprint (one cone radius) with the
   small-scale normal (a quarter cone radius); a swing of more than about 25
   degrees marks a crease. It shades a second sample one cone radius across the
   crease, projects it back onto the surface with Newton steps, and blends it in at
   weight 0.5. Refractive and reflective surfaces are skipped, because SER blends
   base shading only and would smear their secondary light.

`RenderPipeline.CtssSerEnabled` (set to false by `--no-ser`) disables the third
stage, which is how its contribution is measured.

Anti-aliasing is a per-camera choice: select the camera, open the **Anti-Aliasing**
foldout, and set **Anti Aliasing** to **CTSS** (default), **FXAA** or **None**.
Per-camera CTSS knobs appear below it:

- **Cone Coverage** - cone radius in pixels, 0.25-4; 1 traces through the pixel
  corners (the default).
- **AA Debug** - one dropdown for both methods: FXAA threshold/direction and
  CTSS sample-count/coverage visualisations. Options that do not apply to the
  selected method render normally.

Command line:

```bash
# Deterministic CTSS capture (built-in post effects and denoiser off)
DivisionEngine.Editor.exe --cli shot --ctss --no-post --fixed-frame 8 \
    --width 1280 --height 720 --out ctss.png

# Compare coverage / isolate the edge detector
DivisionEngine.Editor.exe --cli shot --ctss --ctss-coverage 0.5 --no-post --out ctss-half.png
DivisionEngine.Editor.exe --cli shot --ctss --ctss-debug 1 --no-post --out edges.png

# A/B the SER stage
DivisionEngine.Editor.exe --cli shot --ctss --no-ser --fixed-frame 8 --out ctss-no-ser.png

# Headless quality gate: no-AA vs CTSS against a 4x-SSAA reference
DivisionEngine.Editor.exe --cli ctsstest --width 640 --height 360
```

`--no-ctss` switches a CTSS camera to FXAA, which is the cheap fallback for the
voxel path.

CTSS is geometric anti-aliasing: it cannot resolve colour discontinuities from
textures, shadows, or specular highlights inside a hit group. The iterated
fractals (Mandelbulb, Menger sponge, Mandelbox) use conservative distance
estimators rather than true Eikonal SDFs. Tracing a cone against them finds false
partial hits, so CTSS detects such objects (and objects with non-uniform scale)
and keeps the ordinary single-sample trace for those pixels: their silhouettes
stay aliased, but their fine detail is preserved. CTSS applies to the exact SDF
renderer, not the voxel clipmap.

## Quality gate

`--cli ctsstest` is the regression. It renders the default scene three ways with
all post effects off, reflections and refractions disabled and every pass on
pixel centres: no AA, CTSS with cone coverage 1, and a 2x-supersampled reference
that is box-filtered down to the target size (4x SSAA). It then compares
luminance against that reference on two sets of pixels:

- the **edge mask**: high-gradient pixels in the reference (gradient sum above
  0.06), dilated by one pixel;
- the **changed set**: pixels where CTSS and no-AA differ by more than 0.01.

The command exits 1 unless all of these hold:

| Check | Bar |
| --- | --- |
| Non-finite pixels | 0 |
| Edge pixels found | more than 0 |
| Pixels CTSS changes | at least 0.2% of the frame |
| Error reduction over the changed set | at least 5% |
| Error reduction over the whole edge mask | at least 1.2% |

The changed-set bar catches a technique that only perturbs pixels; the edge-mask
bar is the claim CTSS actually makes, and stops SER from passing by touching more
pixels for a smaller average gain. `--fixed-frame` defaults to 2 and `--width` /
`--height` default to 640x360; `--out <dir>` also writes `noaa.png`, `ctss.png`,
`reference.png` and `edges.png`.

CTSS is cheaper than fixed 2x2 supersampling: interior pixels take one primary
sample instead of the two the non-CTSS path takes, and only silhouette-crossing
pixels take four. SER adds a single shading sample on internal-edge pixels.

The exact-SDF raymarcher is compiled as a fast (`SkipOptimization`) variant first,
so a cold cache never blocks the editor on the optimized build. The optimized
variant is only built when **Optimize SDF Shader In Background** is enabled, or
directly with `DIVISION_SDF_SHADER_OPT=1`; `DIVISION_SDF_SHADER_OD=1` keeps the
fast variant while iterating. Both variants are cached on disk, and a multi-kernel
shader compiles its kernels in parallel.

Cone-edge classification runs in a separate kernel that writes a mask; the main
SDF kernel reads an SRV copy, because D3D11 does not allow one dispatch to consume
a texture as both a UAV and an SRV. Resource slots are emitted as explicit
`register(tN/uN)` declarations in field order, which is what lets one struct
declare five kernels with different resource sets.
