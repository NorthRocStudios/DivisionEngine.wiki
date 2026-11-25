Each camera is an entity with `Transform` + `Camera`. Optional `PostProcessing` on the same entity controls the post chain, and `Player` makes the camera controllable at runtime.

## Camera

| Field | Default | Meaning |
| --- | --- | --- |
| `isActive` | true | Candidate for rendering; the editor camera toggles this during play |
| `fieldOfView` | 75 | Vertical field of view in degrees |
| `nearClip` | 0.01 | Near plane |
| `farClip` | 10000 | Far plane |
| `maxRaySteps` | 256 | Maximum raymarch steps per primary ray |
| `maxShadowRaySteps` | 256 | Maximum steps per shadow ray |
| `antiAliasing` | `FXAA` | `None`, `FXAA` or `CTSS` |
| `fxaaThreshold` | 0.07 | FXAA edge luminance threshold |
| `fxaaStrength` | 0.5 | FXAA blur strength |
| `fxaaKernelSize` | 2 | FXAA edge blur radius |
| `ctssConeCoverage` | 1 | CTSS cone radius in pixels; 1 reaches pixel corners |
| `debugCTSS` | `Disabled` | Shared AA debug view (FXAA threshold/direction, CTSS samples/coverage) |
| `enableDenoise` | true | Unified reflection/refraction denoiser |
| `denoiseStrength` | 1 | Blend back toward the noisy image at 0 |
| `denoisePasses` | 4 | A-trous reflection passes, 1–6 |
| `refractionDenoisePasses` | 3 | Frost blur passes for refraction, 1–4 |
| `enableTemporalDenoise` | true | Accumulate secondary radiance over frames |
| `denoiseTemporalWeight` | 0.08 | Current-frame weight; lower is steadier, higher has less motion lag |

### Multiple cameras

The renderer uses the first camera it finds that also has `PostProcessing`, falling back to the first camera in the world. The SDF shader receives camera view data from the world DTO, which is gathered from the active camera; in practice, keep one active gameplay camera (plus the hidden editor camera) rather than relying on switching between several.

The editor camera is a real entity with `EditorCameraId = 999999999`. `EditorCameraSystem` creates it, activates it outside play mode and deactivates gameplay cameras; during play the reverse happens. The World window hides the editor entity.

### Anti-aliasing

| Mode | Behavior |
| --- | --- |
| `None` | One sample per pixel, no AA pass |
| `FXAA` | Screen-space edge blur after the SDF pass |
| `CTSS` | Cone-traced supersampling inside the SDF pass: edge pixels take a 2×2 subpixel grid, interior pixels one sample |

CTSS is the SDF-specific option and is generally faster than this build's `None` path because it takes fewer interior samples. It applies to the exact SDF renderer, not the voxel clipmap, and falls back to a single sample for fractals and non-uniformly scaled objects. Details, measured results and command-line flags are on [Cone-Traced Supersampling](Cone-Traced-Supersampling).

`debugCTSS` is shared by both methods: `FxaaThreshold` and `FxaaDirection` visualize FXAA, `CtssSamples` and `CtssCoverage` visualize CTSS, and inapplicable options render normally.

### Denoising

The SDF pass writes base, reflection and refraction radiance into separate targets. The unified denoiser filters only the stochastic secondary channels, then a resolve pass recombines them and applies the tonemapper. The camera fields above control it; the algorithm and its measured results are on [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

Turning `enableDenoise` off leaves the noisy path. `--cli shot --no-denoise` does the same for captures.

## PostProcessing

`PostProcessing` must be attached to the camera entity. It is read for the first camera that has one.

| Group | Fields | Default |
| --- | --- | --- |
| Color grading | `hueShift` (-180..180), `saturation`, `lightness`, `contrast` (0..2) | 0, 1, 1, 1 |
| Vignette | `enableVignette`, `vignetteIntensity 0.5`, `vignetteRadius 1`, `vignetteSmoothness 0.7`, `vignetteRoundness 0.8`, `vignetteColor (0,0,0)` | off |
| Blur | `enableBlur`, `blurRadius 5` | off |
| Bloom | `enableBloom`, `bloomIntensity 1`, `bloomThreshold 0.2`, `bloomKnee 0.2`, `bloomRadius 5`, `bloomPasses 3` | off |
| Depth of field | `enableDepthOfField`, `enableAutofocus`, `focusDistance 24`, `focalLength 26` | off |
| Tonemapping | `enableAcesTonemapper` | on |
| Chromatic aberration | `enableChromaticAberration`, `chromaticIntensity 0.003` | off |

Order of operations in the frame:

1. SDF pass (`CTSS` edge pass first when enabled).
2. Unified denoise, if enabled.
3. Resolve pass: add filtered reflection/refraction to base, apply ACES when enabled.
4. Post chain: depth of field, FXAA, blur, HSL grading, bloom, chromatic aberration, vignette.

Depth of field needs the depth buffer and is skipped when it is unavailable. `DOFAutofocusSystem` samples a centre region and moves `focusDistance` toward the average scene depth; `focalLength` controls the falloff.

Bloom is composed from two blur passes; the shader reads texels it writes in the same dispatch, so bloom is the one post effect that is not bit-deterministic across GPUs. The CLI's `--bloom` flag opts in for captures.

## Checkerboard rendering

`EngineSettings.CheckerboardRendering` (default on) dispatches half the pixels each frame: even columns on even frames, odd columns on odd frames, with the shader reconstructing the missing half from the current and previous frame. This halves the primary sample cost at the price of half-rate edge lag on fast motion. Temporal denoise and the checkerboard path are designed to work together.

Deterministic CLI captures disable checkerboard unless `--no-checkerboard` is passed explicitly.

## Frame settings and overrides

`RenderPipeline` exposes static overrides used by tools:

| Member | Effect |
| --- | --- |
| `SampleCountOverride` | Primary samples per pixel |
| `FrameCountOverride` | Fix the frame counter for tests |
| `CheckerboardOverride` | Force checkerboard on/off |
| `ForceCenteredSampling` | Primary rays through pixel centres |
| `DeterministicCapture` | Disable temporal jitter |
| `VoxelModeOverride` / `VoxelResolutionOverride` | Force a render path or clipmap resolution |
| `DenoiseChannelDebug` | Show reflection (1), refraction (2) or base (3) |

`RenderPipeline.CurrentDebugMode` is the shading debug view; see [Rendering API](Rendering-API) for the values.

## Tips

- **Denoise is on by default** for reflective surfaces; disable it only to inspect noise or measure raw performance.
- **CTSS is the recommended exact-SDF AA mode.** Use FXAA when you need the cheapest post pass or are rendering the voxel path.
- **Temporal weight** trades stability for motion lag. Lower it for stills and slow cameras; raise it for fast movement.
- **ACES on, post effects off** gives the most neutral view of the shaded frame. `--no-post` in the CLI disables FXAA, denoise and the colour chain in one switch.
- **Depth of field** is a depth-only effect and does not blur transparent/glass objects realistically; use it for stills and cinematic shots rather than gameplay.

## Limits

- One camera drives the frame; switching cameras live is not a supported workflow.
- No exposure control, LUT or color-grading asset; grading is limited to the four HSL fields.
- Bloom is not deterministic; the other post effects are.
- CTSS does not apply to the voxel clipmap.
- Post-processing does not run when a debug view is active.

See [Rendering Pipeline](Rendering-Pipeline) for the full frame flow and [Division CLI](Division-CLI) for headless capture options.
