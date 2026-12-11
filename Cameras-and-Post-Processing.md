Each camera is an entity with `Transform` + `Camera`. Optional `PostProcessing` on the same entity controls the post chain, and `Player` makes the camera controllable at runtime.

## Camera

| Field | Default | Meaning |
| --- | --- | --- |
| `isActive` | true | Whether the camera supplies the active view to the world data, audio listener and editor handles; the editor camera toggles this during play |
| `fieldOfView` | 75 | Vertical field of view in degrees |
| `nearClip` | 0.01 | Near plane |
| `farClip` | 10000 | Far plane |
| `maxRaySteps` | 256 | Maximum raymarch steps per primary ray |
| `maxShadowRaySteps` | 256 | Maximum steps per shadow ray |
| `antiAliasing` | `CTSS` | `None`, `FXAA` or `CTSS` |
| `fxaaThreshold` | 0.07 | FXAA edge luminance threshold |
| `fxaaStrength` | 0.5 | FXAA blur strength |
| `fxaaKernelSize` | 2 | FXAA edge blur radius |
| `ctssConeCoverage` | 1 | CTSS cone radius in pixels, 0.25–4; 1 reaches pixel corners |
| `debugCTSS` | `Disabled` | Shared AA debug view (FXAA threshold/direction, CTSS samples/coverage) |
| `enableDenoise` | true | Unified reflection/refraction denoiser |
| `denoiseStrength` | 1 | Blend back toward the noisy image at 0; 0 also disables the denoise passes |
| `denoisePasses` | 4 | A-trous reflection passes, 1–6 |
| `refractionDenoisePasses` | 3 | Frost blur passes for refraction, 1–4 |
| `enableTemporalDenoise` | true | Accumulate secondary radiance over frames |
| `denoiseTemporalWeight` | 0.08 | Current-frame weight, 0.02–0.5; lower is steadier, higher has less motion lag |

### Multiple cameras

Two different lookups decide a frame, and they need not choose the same camera:

- The camera used for the post chain, CTSS settings and denoiser is the first entity the renderer's query visits that has `Transform` + `Camera` + `PostProcessing`, falling back to the first entity with `Transform` + `Camera` (`RenderPipeline.FindPostProcessCamera`). This lookup does not test `Enabled` or `isActive`.
- The view transform in the SDF world DTO is taken from whichever `isActive` camera `SDFRenderSystem.GetFullWorldSDFData` visits last; the clip planes and ray-step counts come from the last non-editor camera it visits. Disabled entities are skipped, and if no enabled non-editor camera exists the clip settings fall back to an enabled editor camera.

In practice, keep one active gameplay camera (plus the hidden editor camera) rather than relying on switching between several: with more than one candidate the view can come from a different camera than the post chain, and the winner depends on query order.

The editor camera is a real entity with `EditorCameraId = 999999999`. `EditorCameraSystem` creates it, activates it outside play mode (and while a play session is paused) and deactivates gameplay cameras; during play the reverse happens and every scene camera is activated. The World window hides the editor entity.

### Anti-aliasing

| Mode | Behavior |
| --- | --- |
| `None` | No AA reconstruction; the primary pass still takes its sample count (`samplesPerPixel`, two by default) |
| `FXAA` | That same primary pass, then a screen-space edge blur after the SDF pass |
| `CTSS` | Cone-traced supersampling inside the SDF pass: edge pixels take a 2×2 subpixel grid, interior pixels one sample |

CTSS is the SDF-specific option and is generally faster than this build's `None` path because it takes fewer interior samples. It applies to the exact SDF renderer, not the voxel clipmap, and falls back to a single sample for fractals and non-uniformly scaled objects. Details, measured results and command-line flags are on [Cone-Traced Supersampling](Cone-Traced-Supersampling).

When CTSS is enabled the pass is split in three: an edge-mask kernel runs before the primary trace, and a sub-pixel edge-reconstruction kernel (`ExecuteSer`) runs after it. `RenderPipeline.CtssSerEnabled` (default on) controls the last one; `--cli shot --no-ser` turns it off for A/B captures.

`debugCTSS` is shared by both methods: `FxaaThreshold` and `FxaaDirection` visualize FXAA, `CtssSamples` and `CtssCoverage` visualize CTSS, and inapplicable options render normally.

### Denoising

The SDF pass writes base, reflection and refraction radiance into separate targets. The unified denoiser filters only the stochastic secondary channels, then a resolve pass recombines them and applies the tonemapper. The camera fields above control it; the algorithm and its measured results are on [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

Turning `enableDenoise` off leaves the noisy path. `--cli shot --no-denoise` does the same for captures.

## PostProcessing

`PostProcessing` must be attached to the camera entity. It is read for the first camera that has one; that camera (or the first camera, if none has `PostProcessing`) supplies the anti-aliasing and denoise fields used for the frame.

| Group | Fields | Default |
| --- | --- | --- |
| Color correction | `hueShift` (-180..180), `saturation`, `lightness`, `contrast` (0..2) | 0, 1, 1, 1 |
| Color correction curves | `toneCurve`, `redCurve`, `greenCurve`, `blueCurve` (animation curves), `colorCurveStrength 1` | identity ramps |
| Vignette | `enableVignette`, `vignetteIntensity 0.5`, `vignetteRadius 1`, `vignetteSmoothness 0.7`, `vignetteRoundness 0.8`, `vignetteColor (0,0,0)` | off |
| Blur | `enableBlur`, `blurRadius 5` | off |
| Bloom | `enableBloom`, `bloomIntensity 1`, `bloomThreshold 0.2`, `bloomKnee 0.2`, `bloomRadius 5`, `bloomPasses 3` | off |
| Depth of field | `enableDepthOfField`, `enableAutofocus`, `focusDistance 24`, `focalLength 26` | off |
| Tonemapping | `enableAcesTonemapper` | on |
| Lens distortion | `enableLensDistortion`, `lensDistortionMode` (`Barrel`, `Pincushion`, `Fisheye`, `Spherical`, `Mustache`), `lensDistortionIntensity 0.3`, `lensDistortionScale 1`, `lensDistortionFieldOfView 100`, `lensDistortionCenter (0.5,0.5)`, `lensDistortionEdgeMode` (`Clamp`, `Mirror`, `Black`) | off |
| Chromatic aberration | `enableChromaticAberration`, `chromaticAberrationMode` (`Radial`, `Horizontal`, `Vertical`), `chromaticAberrationColorMode` (`Rgb`, `RedCyan`, `BlueYellow`, `MagentaGreen`, `Spectral`), `chromaticIntensity 0.003`, `chromaticFalloff 1`, `chromaticCenter (0.5,0.5)` | off |

Each group in the Properties window is a collapsible `[Foldout]` card. Color Correction starts
expanded and the other effect groups start collapsed, so the card stays compact until a
setting is needed. The expand/collapse state is remembered per camera for the session.

Order of operations in the frame:

1. SDF pass (`CTSS` edge pass first when enabled, sub-pixel edge reconstruction after).
2. Unified denoise, if enabled.
3. Resolve pass: add filtered reflection/refraction to base, apply ACES when enabled.
4. Post chain: depth of field, FXAA, blur, colour correction, lens distortion, bloom, chromatic aberration, vignette.
5. Custom post-process effects on the camera, in chain order.

The colour-correction curves are animation curves baked into a 256x1 LUT on the CPU and composed as `perChannel(tone(input))`, so one lookup handles each channel. Identity curves skip the curve blend; `colorCurveStrength` mixes it back toward the HSL-graded colour. The curve editor, key and tangent model are covered on [Animation Curves](Animation-Curves).

Lens distortion samples the frame bilinearly at pixel centres and normalizes the radius to the farthest corner, so each profile behaves the same at any aspect ratio and a zero-strength profile is an exact copy. `lensDistortionFieldOfView` drives the fisheye and spherical projections; `lensDistortionScale` zooms the result to crop or reveal the frame edges.

Chromatic aberration splits the channels along the selected geometry and recombines them with the chosen colour ramp. The Spectral mode uses five weighted taps across a red-green-blue ramp for smoother rainbow fringes. Sampling is bilinear and edge-clamped, so the effect never leaves the dark border the old fixed-offset implementation produced.

Depth of field needs the depth buffer and is skipped when it is unavailable. With `enableAutofocus`, `DOFAutofocusSystem` updates every fourth frame: it focuses on the closest non-background surface inside the central 25% of the shorter screen dimension (clamped to 0.5–1000 m) and derives `focalLength` from the scene depth range (0.3× the range, clamped to 5–100), using it as the blur falloff distance. Without autofocus both fields are authored directly.

Bloom is composed from two blur passes; the shader reads texels it writes in the same dispatch, so bloom is the one post effect that is not bit-deterministic across GPUs. Bloom is only enabled for the CLI's sample effect set, so `--cli shot --effects --bloom` is the capture combination that opts it in.

## Custom post-process effects

Project-defined effects run after the whole built-in chain, so a custom shader sees the finished, tonemapped and vignetted image. An effect is an ordinary ECS component on the camera entity: it derives from `CustomPostProcessComponent` and is marked with `[CustomPostProcess(typeof(MyShader))]`. The base class supplies `enabled` (default true) and `sortOrder`, and each public field that shares its name with a shader uniform is uploaded to it every frame. `CustomPostProcessRegistry` discovers shaders and components in the engine and project assemblies, so a script recompile adds an effect without restarting the editor.

The `PostProcessing` card presents them: the built-in fields stay in their foldout groups, and the custom effects appear below them as cards with an enable toggle, position in the chain, their own fields and an **Add Effect** menu. Lower `sortOrder` runs first; the up/down buttons renumber the chain in steps of 10, and ties fall back to the attribute's `Order` and then the display name. Effects can optionally read the depth/normal buffer, which is passed whenever it exists, so they can do depth-aware grading and overlays.

Custom effects need a `PostProcessing` component on the camera to run, and the whole post stage — built-in and custom — is skipped while a shading debug view (`RenderPipeline.CurrentDebugMode`) is active. See [Custom Post-Process Effects](Custom-Post-Process-Effects) for the shader contract, the built-in `width`, `height`, `aspect`, `time`, `deltaTime` and `frameCount` uniforms, and the `--cli custompost` test.

## Checkerboard rendering

`EngineSettings.CheckerboardRendering` (default on) dispatches half the pixels each frame: one column in every two, with the column parity flipping every frame and every row, so the shaded set is a checkerboard. The SDF shader fills the unrendered half from the previous frame's texture, and the temporal denoiser carries its accumulated reflection/refraction history forward for those pixels instead of blending in stale spatial results. This halves the primary sample cost at the price of half-rate edge lag on fast motion. Temporal denoise and the checkerboard path are designed to work together.

Deterministic captures (`--fixed-frame`) disable checkerboard, and `--no-checkerboard` sets the same flag explicitly; `CheckerboardOverride` can force it back on for a test that needs the half-resolution path.

## Frame settings and overrides

`RenderPipeline` exposes static overrides used by tools:

| Member | Effect |
| --- | --- |
| `SampleCountOverride` | Primary samples per pixel when CTSS is off (the engine otherwise uses 2) |
| `FrameCountOverride` | Fix the frame counter for tests |
| `CheckerboardOverride` | Force checkerboard on/off |
| `ForceCenteredSampling` | No-op kept for existing call sites; every mode now samples pixel centres |
| `DeterministicCapture` | Disable the checkerboard/temporal path for a fixed-frame, caller-driven capture |
| `CtssSerEnabled` | Run the CTSS sub-pixel edge-reconstruction kernel (default on) |
| `VoxelModeOverride` / `VoxelResolutionOverride` | Force a render path or clipmap resolution |
| `DenoiseChannelDebug` | Show reflection (1), refraction (2) or base (3) |

`RenderPipeline.CurrentDebugMode` is the shading debug view; see [Rendering API](Rendering-API) for the values.

## Tips

- **Denoise is on by default** for reflective surfaces; disable it only to inspect noise or measure raw performance.
- **CTSS is the recommended exact-SDF AA mode.** Use FXAA when you need the cheapest post pass or are rendering the voxel path.
- **Temporal weight** trades stability for motion lag. Lower it for stills and slow cameras; raise it for fast movement.
- **ACES on, post effects off** gives the most neutral view of the shaded frame. `--no-post` in the CLI clears FXAA, the denoiser, depth of field, blur, bloom, chromatic aberration, vignette and the HSL fields in one switch; lens distortion, the colour curves and custom effects are left in place.
- **Depth of field** is a depth-only effect and does not blur transparent/glass objects realistically; use it for stills and cinematic shots rather than gameplay.

## Limits

- One camera drives the frame; switching cameras live is not a supported workflow.
- No exposure control or external LUT/color-grading asset; grading is the HSL fields plus the four colour-correction curves.
- Bloom is not deterministic; the other post effects are.
- CTSS does not apply to the voxel clipmap.
- Post-processing does not run when a shading debug view (`RenderPipeline.CurrentDebugMode`) is active; the CTSS sample/coverage debug views instead skip denoise and the resolve pass while the post chain still runs. A custom effect with no `PostProcessing` component on its camera is never run.
- A camera lookup for post-processing does not test `Enabled`, so switching a camera entity off does not stop its `PostProcessing` from being selected; remove the component to take it out of the chain.

See [Rendering Pipeline](Rendering-Pipeline) for the full frame flow, [Custom Post-Process Effects](Custom-Post-Process-Effects) for project effects, [Animation Curves](Animation-Curves) for the grading curves, and [Division CLI](Division-CLI) for headless capture options.
