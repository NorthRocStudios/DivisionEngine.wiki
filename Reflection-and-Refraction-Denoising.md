A full GGX microfacet BRDF is only affordable because the image is denoised: the
ray marcher traces one stochastic reflection ray per primary sample, and
everything that is *not* stochastic - direct light, shadows, ambient occlusion,
albedo textures and refraction - stays exact. A camera samples twice per pixel when
CTSS is off; with CTSS on, the primary pass takes one centre sample (four on
silhouette pixels) and the secondary kernels trace one sample per pixel.

The previous pipeline ran two denoisers back to back over the whole tonemapped
colour: a bilateral "Division" filter and a two-pass A-Trous wavelet filter. Both
used one roughness value for the entire object, both blurred albedo and direct
lighting along with the reflection noise, and neither processed objects that only
had refraction (so rough glass without a reflection component was never frosted).
They are replaced by **one** denoiser that filters only the radiance terms that are
actually noisy, followed by a temporal accumulation pass that removes the
frame-to-frame flicker the old spatial blur used to hide.

## How it works

The exact SDF pass writes three linear-radiance targets instead of one
tonemapped colour:

- **base** - direct light, ambient and the first-hit surface shading;
- **reflection** - the stochastic first-surface reflection radiance;
- **refraction** - the refracted light.

It also writes a per-pixel material G-buffer: the roughness sampled from the
material's *roughness texture*, metallic, effect flags and the reflection weight.
The flags are a bit set: 1 = reflection, 2 = refraction, 4 = the exact path split
the channels, 8 = a reflection ray will be traced. The resolve pass adds the
filtered reflection/refraction back to the base and applies ACES. Tonemapping
moved out of the SDF shader into that resolve, so the filter always operates on
linear HDR radiance; with the denoiser switched off the resolve reproduces the
tonemapped SDF frame (apart from the glass Fresnel fix described below).

`UnifiedDenoiseShader` merges the two old filters' ideas:

- an edge-aware **A-Trous wavelet cascade** (5x5 B3-spline kernel `[1 4 6 4 1]/16`,
  normalised by the full kernel) supplies the large-scale averaging;
- a **bilateral** spatial/depth/normal weighting supplies the edge preservation,
  plus a hard object-ID stop so neighbouring objects never mix;
- a **roughness similarity** term (Gaussian, sigma 0.11) keeps a roughness
  texture's smooth and rough regions from being averaged together;
- per-pixel roughness selects how much of each scale applies: a smoothstep gate
  per pass whose lower edge rises with the pass index. A mirror sits below the
  first gate and passes through untouched, a semi-rough surface blends in the
  wider scales, and rough glass reaches the widest;
- a colour-agnostic neighbourhood-mean anchor clamps fireflies *before* the
  luminance edge stop, so a lone bright sample cannot preserve itself by rejecting
  all of its normal neighbours. The first pass averages the *neighbours* (centre
  excluded) with structural weights only, plus a second wider mean sampled at
  ±6 pixels so a cluster of bright samples cannot inflate its own reference, and
  stores the result in the reflection target's alpha for later passes;
- refraction passes use the same depth/normal/roughness stops but no luminance
  stop. That blurs the refracted background into **frosted glass** in screen space,
  without tracing extra refraction rays. Refraction-only materials are filtered
  too, which the old chain never did.

The renderer drives up to six reflection passes with the step sequence 1, 1, 2, 4,
4, 8 pixels and up to four frosting passes with 2, 2, 5, 10 pixels. Extra passes
reuse the bounded steps instead of doubling past them, which removes noise without
smearing the reflected environment across half the object.

## Temporal accumulation

A purely spatial filter leaves a small residual that changes every frame because
the stochastic samples are decorrelated per frame; that residual reads as flicker.
The old denoiser hid it by blurring harder. `TemporalDenoiseShader` instead
accumulates the denoised reflection/refraction channels over frames:

- the world position is reconstructed from the depth buffer and reprojected through
  the previous frame's camera (the engine has no motion vectors, but for static
  geometry this reprojection is exact);
- a history sample is rejected unless the ray distance (relative error under 0.03),
  normal (dot above 0.9), object index and roughness (within 0.06) all match the
  current pixel, which handles disocclusions, camera cuts and texture roughness
  boundaries;
- the history colour is clamped to the current frame's local 3x3 min/max, so stale
  or disoccluded content cannot leave a trail;
- the current-frame weight is the camera's **Temporal Weight** for a static camera
  (default 0.08, strong accumulation), and rises towards 0.5 as the reprojected
  pixel moves, so moving edges do not lag;
- a second guard compares the current reflection against the history luminance
  (`3 * history + 0.02`): a single-sample sun hit cannot spike through the
  accumulation, while a persistent feature ramps in over a few frames;
- under checkerboard rendering, the half of the frame that was not refreshed keeps
  its accumulated result unchanged and refreshes on the next frame, so the editor's
  default half-resolution path gets the same stability.

One dispatch per frame, two ping-pong history textures per channel, one previous
depth-normal copy and a per-pixel roughness carried in the refraction history's
alpha implement it. The history is reset on resize, on world bind/unbind, on a
camera switch, on a render-path switch, and by the CLI between headless test
configurations; a large camera jump also invalidates it for that frame.

Two details matter for stationary accumulation to actually converge: the depth
buffer stores **ray distance**, so validation must compare ray lengths (not forward
depth, which differs by 1/cos at the edge of the frame), and the reprojected sample
must be the pixel containing the projected point (rounding `pixel + 0.5` up samples
the neighbouring pixel and produces a subtle blur/ghost instead of accumulation).

## Reflection cutoff (`SDFMaterial`)

`SDFMaterial.reflectionCutoff` (0-1, default **0.65**) is evaluated **per pixel**
from the roughness texture. Pixels above it skip reflection ray tracing entirely and
add **no reflection contribution**: their shading is the base ambient/direct term.
The earlier version sampled the sky here, which made rough surfaces look like they
were reflecting a bright skybox and double-counted the ambient term; removing it
keeps a rough metal's brightness governed by the lighting that is already in the
base. Because the test is per pixel, a roughness texture only traces - and
therefore only produces radiance to denoise - in its smoother areas; its rough
texels carry no reflection radiance and come out of the filter unchanged, which the
quality gate checks explicitly.

The camera component exposes the matching unified controls: **Enable Denoise**,
**Denoise Strength**, **Denoise Passes** (reflection A-Trous scales, 1-6),
**Refraction Denoise Passes** (frost blur scales, 1-4), **Enable Temporal Denoise**
and **Temporal Weight** (lower = more stable, higher = less motion lag).

One long-standing bug was fixed as part of the split:

- the glass Fresnel split used `cosTheta` from the *last* reflection bounce rather
  than the primary hit, so a glass surface's reflectivity varied with the
  stochastic ray direction and its "stable" base channel was noisy.

That is now evaluated from the primary hit by both the reflection and refraction
kernels (`PBR.FresnelSchlick` on the primary cosine), so the base is genuinely
noise-free. Above-cutoff pixels no longer add a sky approximation to the base
either, so rough surfaces are lit by ambient/direct only.

## Measured results

`--cli denoisetest` builds a deterministic scene with metal spheres from mirror to
rough, glass spheres from polished to frosted (including one refraction-only
sphere), a metal slab carrying a checkerboard roughness texture (smooth blocks
below the cutoff, rough blocks above it) and diffuse floor/backdrop surfaces. It
renders the same sample sequence with the denoiser off and on, a 32-spp reference,
debug views of the material flags, per-pixel roughness and cutoff mask, and an
8-frame live sequence for temporal stability. The table is the report that run
prints, at 640x360 with 2 spp against the 32-spp reference:

| Check | Before (noisy) | After (denoised) | Change |
| --- | ---: | ---: | ---: |
| Metal reflection RMSE, all traced pixels | 0.02502 | 0.01599 | **-36%** |
| Metal reflection RMSE, roughness 0.12-0.6 | 0.04847 | 0.02999 | **-38%** |
| Mirror RMSE, roughness < 0.12 | 0.01133 | 0.01132 | ~0% |
| Metal RMSE, roughness 0.10-0.25 | 0.03562 | 0.02717 | -24% |
| Metal RMSE, roughness 0.25-0.45 | 0.04274 | 0.03496 | -18% |
| Metal RMSE, roughness 0.45-0.70 | 0.05411 | 0.02224 | **-59%** |
| Frosted-glass high-frequency energy | 0.04685 | 0.02535 | **-46%** |
| Refraction-only glass high-frequency energy | 0.05442 | 0.03169 | **-42%** |
| Smooth glass high-frequency energy | 0.02511 | 0.02466 | -2% (stays sharp) |
| Temporal std, secondary pixels (8 live frames) | 0.00749 | 0.00028 | **-96%** |
| Temporal std, spatial filter only (same sequence) | 0.00170 | 0.00028 | **-84%** |
| Temporal std, checkerboard path | 0.00150 | 0.00021 | **-86%** |
| Temporal frame-to-frame change | 0.00815 | 0.00021 | **-97%** |
| Ray steps per reflective pixel, cutoff 1.0 -> 0.4 | 0.3126 | 0.2608 | **-17%** |
| Diffuse/sky pixels changed by the filter | - | **0** of 188,316 | bit-identical |
| Rough (above-cutoff) texels changed | - | **0** of 5,883 | not denoised (2-px block edges excluded) |
| NaN/Inf pixels | - | 0 | - |

Each row feeds a gate except the three per-band RMSE rows, which are printed to show
where the filter trades noise for bias. The command exits 1 unless the non-reflective
pixels are bit-identical, reflection RMSE improves by at least 5% overall and 10% on
the semi-rough band, the mirror does not get blurrier than 5%, frosted glass loses at
least 15% of its high-frequency energy (20% for refraction-only glass), smooth glass
keeps at least 70% of it, above-cutoff texels change by at most 1e-5 mean and in at
most 2% of their pixels, the cutoff saves at least 8% of raymarch steps, the temporal
checks pass, and there are no NaN/Inf pixels.

The denoiser's cost is measured with `--cli bench --width 1280 --height 720` against
`--no-denoise`; the exact SDF pass dominates either side of the comparison, so
run-to-run GPU clock variance is of the same order as the denoiser.

## Non-finite radiance and fireflies

A NaN or Inf in one pixel is not a one-pixel problem: the 5x5 A-Trous passes and the
temporal history both spread it into an axis-aligned black block. The pipeline is
now guarded at every stage, and the likely upstream sources are fixed:

- **Point lights** clamp the zero-distance case (`distanceSq >= 0.0025`), cap the
  attenuation at 1000 and the contribution at 512 luminance, so a light sitting on
  (or inside) a surface no longer divides by zero or blows the neighbouring
  highlight out.
- **HDRI lookups** normalise the direction defensively and clamp the equirectangular
  `y` before `acos`, so a reflection pointing straight up/down cannot produce a NaN
  UV. The bilinear mip sampler rejects non-finite UVs, and a non-finite HDRI sample
  falls back to the environment's sky colour instead of black.
- **The SDF sample loop** drops non-finite samples and renormalises by the number of
  valid samples, rather than letting one bad sample poison the pixel average.
  Reflection and refraction radiance are softly capped in luminance (64).
- **The spatial filter, temporal accumulator and resolve pass** sanitise every read,
  skip invalid neighbours, and always write finite radiance. If the centre pixel is
  invalid the filter uses the neighbour average instead of a zero, so a bad sample
  cannot become a black block.

`--cli denoisetest --nan-test` is the regression for this: it places a point light
exactly on a sphere's front surface and puts the camera's centre ray through that
same point (zero light distance), then asserts the frame has no NaN, the centre is
lit, and the centre 9x9 neighbourhood has no black hole. `--donut-test` renders the
rim-lit torus/point-light/HDRI combination from the reported project and also
checks for black islands and non-finite pixels.

## Command line

```bash
# Full denoise quality gate (writes noisy, denoised, temporal, reference and channel
# PNGs, masks, temporal-std maps and a difference image); exits 1 on any failed check
DivisionEngine.Editor.exe --cli denoisetest --width 640 --height 360 --out artifacts/denoisetest

# Change the noisy sample count or converged reference; skip the gates; capture motion
DivisionEngine.Editor.exe --cli denoisetest --spp 4 --out artifacts/denoisetest-4spp
DivisionEngine.Editor.exe --cli denoisetest --reference-spp 64 --out artifacts/denoisetest64
DivisionEngine.Editor.exe --cli denoisetest --no-gates --out artifacts/denoisetest-images
DivisionEngine.Editor.exe --cli denoisetest --motion --out artifacts/denoisetest-motion

# Compare temporal accumulation with the spatial filter alone
DivisionEngine.Editor.exe --cli denoisetest --no-temporal --out artifacts/denoisetest-spatial

# Very rough metal sphere above the cutoff (base shading) versus traced (cutoff 1.0)
DivisionEngine.Editor.exe --cli denoisetest --rough-sphere --no-gates --out artifacts/denoisetest-rough
DivisionEngine.Editor.exe --cli denoisetest --rough-sphere --rough-cutoff 1 --no-gates --out artifacts/denoisetest-rough-traced

# Zero-distance point light / non-finite radiance regression
DivisionEngine.Editor.exe --cli denoisetest --nan-test --out artifacts/denoisetest-nan

# Rim-lit torus + synthetic HDRI reproduction used for the reported black squares
DivisionEngine.Editor.exe --cli denoisetest --donut-test --out artifacts/denoisetest-donut

# Render the debug views directly
DivisionEngine.Editor.exe --cli shot --debug-mode 11 --out roughness.png   # per-pixel roughness
DivisionEngine.Editor.exe --cli shot --debug-mode 12 --out flags.png       # R reflection, G refraction, B traced
DivisionEngine.Editor.exe --cli shot --debug-mode 13 --out cutoff.png      # white = approximated, green = traced
DivisionEngine.Editor.exe --cli shot --denoise-channel 1 --out reflection.png
DivisionEngine.Editor.exe --cli shot --no-temporal --out spatial-only.png

# Denoise off (the old noisy path) and the raw SDF pass
DivisionEngine.Editor.exe --cli shot --no-denoise --out noisy.png
DivisionEngine.Editor.exe --cli shot --no-post --out raw-sdf.png
```

## Limitations

- Temporal accumulation reprojects through the camera, not through object motion
  (the engine has no motion vectors). Static geometry is handled exactly, and the
  depth/normal/object/roughness validation plus the local colour clamp stop most
  disocclusion trails, but a fast-moving object or a reflection of one can leave a
  short ghost. Lower the temporal weight, or disable temporal denoising on the
  camera for those shots.
- Checkerboard rendering is supported: a pixel that was not refreshed this frame
  carries its accumulated reflection/refraction history forward unchanged, and
  refreshes again on the next frame. The denoise test measures this path explicitly
  because it is the editor's default.
- While the denoiser is enabled, thirteen full-resolution `float4` denoise targets are
  allocated: the material G-buffer, the raw reflection and refraction channels, the
  two ping-pong pairs (four targets), the unused-channel scratch target, the four
  temporal history targets and the previous depth-normal copy. That is about 192 MB
  at 1280x720 and roughly 1.7 GB at 4K. The ten filter-only targets are released
  while the camera has denoising off, and the three channels the SDF pass writes
  stay allocated.
- Above the reflection cutoff no reflection contribution is added at all; a very
  rough metal therefore relies on the ambient/direct base and can look flatter (and
  slightly darker) than a fully converged reference. Lower the cutoff to trace more
  rough pixels, or raise it to save raymarch steps.
- With checkerboard rendering, half of the pixels are one frame old by design, so
  fast camera motion shows the same half-rate edge lag as the checkerboard base
  image; this is independent of temporal accumulation.
- The converged reference traces sharp refraction, while frosted glass deliberately
  blurs the refraction channel in screen space. The quality gate therefore judges
  glass by its frost (high-frequency energy) rather than by pixel error against that
  reference. Because refraction now transmits the shaded scene behind the glass,
  the smooth-glass gate allows a little more high-frequency loss than before.
- The voxel clipmap path still uses the old sky lookup above the reflection cutoff
  and does not have the new non-finite-radiance guards (it is a separate preview
  shader with a long optimized compile); the exact path is the supported one.
- The voxel clipmap path feeds its whole shaded colour through the reflection
  channel (it has no separate reflection/refraction split yet), so it is denoised
  like the old full-colour path rather than with the material-aware split.
