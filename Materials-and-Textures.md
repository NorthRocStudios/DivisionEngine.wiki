Materials are per-entity `SDFMaterial` components. They describe how the hit surface responds to light; there is no material asset binding in the scene yet, so two entities that should share a look need the same values copied onto both.

## SDFMaterial

| Field | Default | Meaning |
| --- | --- | --- |
| `albedoColor` | White | Base color; multiplied by the albedo map when one is set |
| `metallic` | 0.8 | Metalness; overridden per pixel by the metallic map |
| `roughness` | 0.2 | Roughness; overridden per pixel by the roughness map |
| `specular` | 1 | Scales the dielectric F0 (`0.16 × specular²`) |
| `ior` | 1.0 | Index of refraction for refraction rays; glass is ~1.5, diamond ~2.42 |
| `ambientOcclusion` | 0.7 | AO amount |
| `ambientRange` | 1 | AO falloff distance |
| `ambientFalloff` | 2 | AO falloff curve; higher = faster falloff |
| `reflectance` | 2 | Reflection intensity multiplier |
| `reflectionCutoff` | 0.65 | Roughness above which reflection rays are skipped per pixel |
| `stepBias` | 1 | Scales this object's raymarch step size, 0.1–1.5 |

Useful conventions:

- A **mirror** is `metallic = 1`, `roughness ≈ 0.02–0.1`, with `Reflections`.
- **Rough metal** is `metallic = 1`, `roughness 0.3–0.6`; above `reflectionCutoff` it stops tracing reflections and relies on ambient/direct light.
- **Glass** is `ior ≈ 1.5`, low roughness, with `Refractions` (and usually `Reflections`), plus an absorption color on the refraction component.
- **Diffuse** surfaces use `metallic = 0`, `roughness ≈ 1`, no reflection/refraction components.

The `reflectionCutoff` is evaluated from the roughness texture per pixel, so a single material can trace reflections in its smooth texels and skip them in its rough ones.

## Texture maps

| Field | Purpose | Sampled by the current shader |
| --- | --- | --- |
| `albedoMap` | Base color | Yes |
| `normalMap` | Normal detail, scaled by `normalStrength` | Yes |
| `roughnessMap` | Per-pixel roughness | Yes |
| `metallicMap` | Per-pixel metalness | Yes |
| `heightMap` | Height/displacement source, scaled by `displaceStrength` | No |
| `emissiveMap` | Emission source | No |

The height and emissive slots are present on the component and in the GPU material data, but the current exact and voxel shaders do not sample them. Do not rely on them for displacement or glow.

All maps are sampled with triplanar projection, so an SDF object does not need UVs or a mesh unwrap.

## UV scale and triplanar mapping

| Field | Default | Meaning |
| --- | --- | --- |
| `uvScale` | (1,1) | Texture tiling |
| `uvOffset` | (0,0) | Texture offset |
| `triplanarBlend` | 1 | Sharpness of the blend between the three projection planes |

Triplanar mapping projects the texture along the three world axes and weights each projection by the surface normal. `triplanarBlend` controls how much the projections overlap:

- `0` gives hard projection seams.
- `1` gives the smoothest blend.
- Intermediate values trade blur for crispness on hard edges.

Because the projection is world-space, moving an object through the world slides its texture unless the projection uses local position; the current shader evaluates it in object-local space, so rotation and translation stay coherent.

## The texture pipeline

Textures are project assets, not per-material copies:

1. Drop a `.png`, `.jpg`, `.jpeg`, `.bmp` or `.tga` into `Assets`. The watcher imports it.
2. Assign it to an `SDFMaterial` field. The field stores an `AssetRef<TextureAsset>` GUID.
3. `TextureSystem` decodes the image, builds a mip chain, and packs every texture into one flat RGBA buffer plus a `TextureMetadata` table.
4. `SDFRenderSystem` writes the texture's metadata index into the object's `SDFObjectDTO`.
5. The SDF shader samples the buffer with point, bilinear or trilinear filtering depending on the geometry and mip estimate.

Any texture change marks the buffer dirty and rebuilds it; **Edit → Reload Textures** forces the same rebuild. A texture that fails to decode simply has no metadata entry, and the material falls back to its scalar value.

### Import settings

| Setting | Values | Default |
| --- | --- | --- |
| Sampling | Point, Bilinear | Bilinear |
| Texture Type | Texture2D, Texture3D, Cubemap | Texture2D |
| Cubemap Layout | None, Equirectangular, Cross, VerticalCross | None |
| Max Mipmap | 0–16 | 12 |

Cubemaps are forced to one mip level. The same texture can be used as a normal map on one material and an albedo map on another; the asset is shared, the interpretation is per slot.

## Sky and environment textures

`Environment.hdriMap` is a separate `AssetRef<TextureAsset>` used by the HDRI sky type. It is sampled as a cubemap/equirectangular lookup and is not part of an `SDFMaterial`. See [Lighting and Environment](Lighting-and-Environment).

## Material assets

`.mat` files are recognized as material assets and loaded as JSON, but scene materials are configured on `SDFMaterial` components. There is no assignment path from a material asset to an entity in the current editor.

## Setup recipes

### Brushed metal

```
SDFMaterial:
  albedoColor  = Gray
  metallic     = 1
  roughness    = 0.35
  reflectance  = 1
Effects: Shadows, Reflections
```

### Frosted glass

```
SDFMaterial:
  albedoColor  = White
  metallic     = 0
  roughness    = 0.45
  ior          = 1.5
  reflectance  = 1
Effects: Shadows, Reflections, Refractions (absorptionColor with alpha ~0.1)
```

The denoiser frosts the refraction channel in screen space; raise `refractionDenoisePasses` on the camera for a softer frost. See [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

### Emissive-looking object

Emissive maps are not sampled yet. To make a bright object, use a high `albedoColor` with low roughness and light it strongly, or use an area light near the surface.

## Limits

- Height/displacement and emissive maps are exposed but not applied.
- No material asset binding, material inheritance or node-based material graph.
- Textures are not streamed per mip on demand; the buffer rebuilds as a whole.
- Metallic and roughness maps are sampled at one mip level estimated from depth and scale, not with anisotropic filtering.

See [Rendering API](Rendering-API) for `TextureSystem` and the DTO fields, and [Cameras and Post Processing](Cameras-and-Post-Processing) for tonemapping and post effects.
