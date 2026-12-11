Lighting has three parts: light components, the `Environment` component that supplies sky/ambient/sun, and per-object effect components that decide which objects cast and receive light. All of them are ordinary ECS components, so everything here is editable in the Properties window and undoable.

An entity with an `Enabled` component set to false contributes nothing: its lights are skipped in the light upload, and its `Environment`, `VolumetricFog`, camera and post-processing components are ignored. See [SDF Modeling](SDF-Modeling#switching-an-entity-off) for the full list of what a switched-off entity skips.

## Lights

| Component | Fields | Direction / position |
| --- | --- | --- |
| `DirectionalLight` | `color` white, `intensity 1` | Direction is the transform's forward axis (local -Z), like a sun |
| `PointLight` | `color` white, `intensity 1`, `radius 10` | Position is the transform position; `radius` is the attenuation cutoff |
| `AreaLight` | `color` white, `intensity 4`, `shape Sphere/Rectangle`, `radius 1.5`, `size (4,2)`, `range 50`, `samples 16`, `epsilon 0.05` | Sphere emitters are omnidirectional; rectangle emitters face along the transform's -Z axis |

`intensity` uses one convention across point and area lights: it is the irradiance the light delivers at one world unit. Replacing a point light with an area light of equal intensity and color therefore keeps the overall brightness and changes only the shadow and highlight shape.

The first enabled directional light in the world supplies `mainLightDir`, which the sky and atmosphere shading use as the sun direction. A scene with no lights gets a zero-intensity magenta directional light injected to keep the shader valid; because that fallback light is directional with an identity rotation, it also points the sun along -Z.

Area lights are covered in detail, including their shadow algorithm and measured accuracy, on [Area Lights](Area-Lights).

## Shadows

`Shadows` controls both casting and receiving for one SDF object.

| Field | Default | Meaning |
| --- | --- | --- |
| `shadowCaster` | true | This object blocks light |
| `shadowReceiver` | true | This object receives shadows |
| `shadowStyle` | `Colored` | `Hard`, `Soft`, `Colored` or `Caustic` |
| `penumbraDistance` | 40 | World-space penumbra length for soft/colored styles |
| `minDistance` | 0.001 | Shadow ray near plane |
| `maxDistance` | 100 | Shadow ray far plane |

Style behavior:

- **Hard** - binary occlusion.
- **Soft** - a smoothstep penumbra over `penumbraDistance`.
- **Colored** - translucent objects tint the shadow using their refraction `absorptionColor` and `absorptionDistance` instead of fully blocking light. This is what gives colored glass colored shadows.
- **Caustic** - adds the caustic transmission term for refractive objects.

Shadow rays stop at the light. A point light passes the hit-to-light distance as the ray's reach and skips the shadow entirely when the receiver is more than twice its radius away; a directional light marches to each caster's own `maxDistance` (default 100). Self-shadowing is skipped per object except for terrain, which marches its own SDF so mountains occlude themselves.

Ambient occlusion is separate from shadows: it samples the second-closest object within `ambientRange`, shaped by `ambientFalloff`, and is configured on `SDFMaterial`. Because it excludes the object itself by design, a single object cannot AO itself; terrain adds its own ridge-based self-occlusion.

## Environment

`Environment` is a world-level component. Only the first enabled Environment in the world is uploaded, so keep one per scene.

| Group | Fields |
| --- | --- |
| Lighting | `ambientStrength 0.15` |
| Sky | `skyType` (`Solid`, `Gradient`, `HDRI`, `Procedural`), `skyIntensity 1` |
| Solid sky | `skyColor` |
| Gradient sky | `topSkyColor`, `middleSkyColor`, `bottomSkyColor` |
| HDRI sky | `hdriMap` (`AssetRef<TextureAsset>`) |
| Atmosphere | `planetRadius 6371000`, `atmosphereHeight 60000`, `atmosphereDensity 1`, `atmosphereExposure 12`, `mieAnisotropy 0.6` |
| Sun | `sunDiscSize 0.0093`, `sunFalloff 0.010`, `sunIntensity 8`, `sunColor (1,0.95,0.85,1)` |
| Clouds | `cloudCoverage 0.40`, `cloudDensity 1.2`, `cloudBaseHeight 400`, `cloudThickness 900`, `cloudScale 0.0012`, `cloudSpeed 1` |
| Wind | `windDirection (0.5,0.5)`, `windStrength 0.3`, `windFrequency 1.6` |

Sky types:

- **Solid** - flat `skyColor` times `skyIntensity`, plus a small Rayleigh-style glow towards the sun.
- **Gradient** - vertical blend through the three colors with a horizon glow, times `skyIntensity`.
- **HDRI** - equirectangular/cross/cubemap texture sampled by direction, multiplied by `skyIntensity`.
- **Procedural** - physically based atmosphere plus a sun disc and cloud layer; the atmosphere, sun and cloud fields drive it.

A sun disc and halo are added on top of solid, gradient and HDRI skies from the main light direction; the procedural sky computes its own sun from the same sun fields. `skyIntensity` scales solid, gradient and HDRI skies only: the procedural sky's brightness comes from `sunIntensity` and `atmosphereExposure`.

Ambient light is derived from `skyColor` and `ambientStrength` for every sky type, so switching to an HDRI sky changes the background and reflections but not the ambient term.

## Fog

The `VolumetricFog` component and its `SDFWorldDTO` fields exist, and `SDFRenderSystem` uploads the first fog component in the world, but **the current exact and voxel shaders do not sample the fog fields**. Setting the fields has no visible effect yet.

| Field | Default | Meaning |
| --- | --- | --- |
| `density` | 0.05 | Higher is thicker |
| `color` | (0.5,0.6,0.7,1) | Fog color |
| `absorption` | 0.1 | Light absorbed along the ray |
| `scattering` | 0.5 | Light scattered into the view |
| `anisotropy` | 0.6 | -1 back scatter, 0 isotropic, 1 forward scatter |

Only the first enabled fog component in the world is uploaded. Fog is not volumetric light shafts: it does not shadow or scatter from area lights as a participating medium, and clouds are a sky-layer effect rather than world-space volumes.

## Reflections and refractions

These effect components are per object and feed the material-aware denoiser:

| Component | Fields | Meaning |
| --- | --- | --- |
| `Reflections` | `hasReflections`, `reflectionShadows`, `rayStepsFalloff 3`, `maxBounces 2` | Enable reflection rays, reflection shadows and per-bounce step budget |
| `Refractions` | `hasRefractions`, `absorptionColor` (white, alpha 0.1), `absorptionDistance 1`, `maxRaySteps 196`, `maxRecursionTraces 4` | Enable refractive transmission and tint |

Reflections are stochastic (one ray per sample); the camera's denoiser and temporal accumulation clean them. Refractions are traced deterministically for the first surface, then optionally through further refractive objects, with `absorptionColor` and `absorptionDistance` giving the glass its inner tint: the Beer-Lambert transmittance is `absorptionColor ^ (thickness × alpha / absorptionDistance)`, so a larger distance makes the glass clearer and a bigger alpha makes it denser.

## Lighting recipes

### Sunny outdoor scene

1. Add a `DirectionalLight` entity and rotate it so its forward axis points down into the scene.
2. Add an `Environment` with `skyType = Procedural`; tune `sunIntensity`, `atmosphereExposure` and cloud fields.
3. Give the ground/terrain a `Shadows` component with a large `maxDistance` and `penumbraDistance`.
4. Add a point or area light only for local accents.

### Studio product shot

1. Add an area light with `shape = Rectangle`, intensity matching the former point light, and size proportional to the softbox.
2. Point the rectangle's -Z axis at the subject.
3. Raise `samples` (16 → 32–64) to remove dither from a large softbox.
4. Use a gradient or solid sky with low `ambientStrength`, and a dark floor.

### Colored glass

1. Give the object `SDFMaterial` with `ior ≈ 1.5`, low roughness, and `Refractions` with an absorption color.
2. Add `Shadows` with `shadowStyle = Colored`.
3. Put a light behind the glass; the shadow takes the absorption tint.
4. Add `Reflections` for the specular highlight and enable camera denoising.

## Limits

- One Environment and one fog component are used per world.
- Only point, directional and area lights exist; spot lights are not implemented.
- `VolumetricFog` is uploaded but not sampled by either SDF shader.
- Ambient occlusion approximates occlusion with the second-closest object, so objects do not self-occlude (terrain excepted).
- Area light shadows are approximated by the minimal tangent cone search; very large emitters in concave corners are the known weak case (see [Area Lights](Area-Lights)).
- The voxel clipmap path simplifies lighting: area lights become point lights at the emitter centre, every `shadowStyle` uses the same penumbra march, and normal maps are ignored.

See [Cameras and Post Processing](Cameras-and-Post-Processing) for tonemapping, bloom and depth of field, and [Rendering Pipeline](Rendering-Pipeline) for how lights become `SDFLightDTO`s.
