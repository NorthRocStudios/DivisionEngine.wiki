Materials are per-entity components. `SDFMaterial` describes how a primitive or fractal surface responds to light, and `SDFTerrainMaterial` does the same for a terrain's ground, cliff and snow layers. There is no material asset binding in the scene yet, so two entities that should share a look need the same values copied onto both.

## SDFMaterial

| Field | Default | Meaning |
| --- | --- | --- |
| `albedoColor` | White | Base color, used where no albedo map is assigned (an assigned map replaces it) |
| `metallic` | 0.8 | Metalness; the metallic map overrides it per pixel |
| `roughness` | 0.2 | Roughness; the roughness map overrides it per pixel, and the shader clamps the result to a 0.045 floor |
| `specular` | 1 | Scales the dielectric F0 (`0.16 × specular²`) |
| `ior` | 1.0 | Index of refraction for refraction rays, range 1–3; glass is ~1.5, diamond ~2.42 |
| `ambientOcclusion` | 0.7 | AO amount: how much of the computed occlusion is applied |
| `ambientRange` | 1 | AO falloff distance |
| `ambientFalloff` | 2 | AO falloff curve; higher = faster falloff |
| `reflectance` | 2 | Multiplier on the Fresnel term of reflection and refraction rays; 1 is the standard response, above 1 enhances it |
| `reflectionCutoff` | 0.65 | Roughness above which reflection rays are skipped per pixel |
| `stepBias` | 1 | Multiplies this object's raymarch step distance, 0.1–1.5; terrain height fields are not scaled by it |

Useful conventions:

- A **mirror** is `metallic = 1`, `roughness` at or near the 0.045 shader floor, with `Reflections`. Roughness below the floor is clamped, so 0.02 and 0.045 render the same.
- **Rough metal** is `metallic = 1`, `roughness 0.3–0.6`; above `reflectionCutoff` it stops tracing reflections and relies on ambient/direct light.
- **Glass** is `ior ≈ 1.5`, low roughness, with `Refractions` (and usually `Reflections`), plus an absorption color and `absorptionDistance` on the refraction component.
- **Diffuse** surfaces use `metallic = 0`, `roughness ≈ 1`, no reflection/refraction components.

The `reflectionCutoff` is evaluated from the roughness texture per pixel, so a single material can trace reflections in its smooth texels and skip them in its rough ones.

## Texture maps

| Field | Purpose | Exact shader | Voxel clipmap |
| --- | --- | --- | --- |
| `albedoMap` | Base color; replaces `albedoColor` when assigned | Yes | Yes |
| `normalMap` | Normal detail, scaled by `normalStrength` | Yes | No |
| `roughnessMap` | Per-pixel roughness, floored at 0.045 | Yes | Yes |
| `metallicMap` | Per-pixel metalness | Yes | Yes |
| `heightMap` | Height/displacement source, scaled by `displaceStrength` | No | No |
| `emissiveMap` | Emission source | No | No |

The height and emissive slots are present on the component and in the object DTO (`displaceTexMetaID`, `emissionTexMetaID`), but neither the exact nor the voxel shader samples them, and `heightMap` does not displace the raymarched surface. Do not rely on them for displacement or glow.

The exact shader samples albedo, normal, roughness and metallic maps; the voxel clipmap path samples albedo, roughness and metallic and leaves the geometric normal flat, so normal maps only show in the exact path.

All `SDFMaterial` maps are sampled with triplanar projection, so an SDF object does not need UVs or a mesh unwrap. Terrain layer maps use the terrain's own projection instead (see [Terrain materials](#terrain-materials)).

## UV scale and triplanar mapping

| Field | Default | Meaning |
| --- | --- | --- |
| `uvScale` | (1,1) | Local units covered by one texture repeat; only `x` is read, so tiling is uniform on every axis |
| `uvOffset` | (0,0) | Stored on the component and uploaded, but the current shaders do not apply it |
| `triplanarBlend` | 1 | Exponent applied to the surface normal before the three projection weights are normalized |

Triplanar mapping projects the texture along the three object-local axes (YZ, XZ and XY) and weights each projection by the surface normal. `triplanarBlend` is that weight exponent: the weights are `normalize(|n| ^ triplanarBlend)`.

- `1` gives the standard, smooth three-way blend.
- Higher values concentrate the blend on the dominant axis, which keeps faces crisp but hardens the seams between projections.
- `0` averages all three projections equally, the softest and blurriest setting.

The projection uses the object-local position, so it follows the object's rotation and translation instead of sliding through the world when the object moves.

## The texture pipeline

Textures are project assets, not per-material copies:

1. Drop a `.png`, `.jpg`, `.jpeg`, `.bmp` or `.tga` into `Assets`. The watcher imports it.
2. Assign it to an `SDFMaterial` field, to one of an `SDFTerrainMaterial`'s layer fields, or drag it onto the object (see below). The field stores an `AssetRef<TextureAsset>` GUID.
3. `TextureSystem` decodes the image on demand, builds a mip chain down to the texture's Max Mipmap, and packs every texture's mips into one flat RGBA buffer plus a `TextureMetadata` table (buffer offset, resolution, mip count).
4. `SDFRenderSystem` writes the texture's metadata index into the object's `SDFObjectDTO`; an unassigned or failed texture becomes `-1`.
5. The SDF shader samples the buffer with bilinear or trilinear filtering. The mip level is estimated once per hit from the ray depth, the material's tiling and the albedo map's resolution, so all maps on one hit share a mip.

Reloading is explicit. Adding or removing a texture asset, loading a project and changing a texture's import settings each rebuild the whole buffer; editing a texture's pixels on disk does not, because the automatic check only compares the set of texture asset IDs. Use **Edit → Reload Textures** (or the **Reload Textures** button on the texture asset) after editing files. A texture that fails to decode simply has no metadata entry, and the material falls back to its scalar value.

### Import settings

| Setting | Values | Default |
| --- | --- | --- |
| Sampling | Point, Bilinear | Bilinear |
| Texture Type | Texture2D, Texture3D, Cubemap | Texture2D |
| Cubemap Layout | None, Equirectangular, Cross, VerticalCross | None |
| Max Mipmap | 0–16 | 12 |

Changing any of these reimports the asset and marks the texture buffer dirty. Cubemaps are forced to one mip level, and Max Mipmap caps the mip chain that the buffer stores. Texture Type only changes behaviour for Cubemap (the single mip); `Texture3D` is stored but no SDF shader samples a volume. Sampling is stored on the asset, but the SDF shaders always filter bilinearly (with mip blending when the mip level is fractional), so Point sampling is not currently honoured. The same texture can be used as a normal map on one material and an albedo map on another; the asset is shared, the interpretation is per slot.

## Dropping a texture onto an object

A texture asset can be dragged from the Assets window straight onto a surface in the Environment window's render view:

1. Drag a texture asset card over the view. Only texture assets are accepted.
2. The renderer's object ID buffer is read under the pointer. The drop highlight appears only when the pointer is over a rendered entity that owns a material.
3. Drop it. An `SDFTerrainMaterial` takes the texture as its **ground albedo** map; otherwise an `SDFMaterial` takes it as its **albedo** map. A terrain material wins over a legacy `SDFMaterial` on the same entity, because the terrain renders through the terrain material.
4. The assignment goes through the same path as a property edit, so it is one undoable change and an open Properties window refreshes.

Entities without either material component reject the drop. `DivisionEngine.Editor.exe --cli environmentdroptest` checks the target resolution (including the terrain-over-legacy rule), the bottom-up object ID lookup and the undoable assignment.

## Sky and environment textures

`Environment.hdriMap` is a separate `AssetRef<TextureAsset>` used by the HDRI sky type. Import the panorama, set its **Cubemap Layout** (`Equirectangular` for a panorama, `Cross` or `VerticalCross` for a packed cross), assign it to `hdriMap` and set `Environment.skyType` to `HDRI`. The sky lookup samples the buffer bilinearly and multiplies the result by `skyIntensity`; reflections that miss geometry use the same lookup. It is not part of an `SDFMaterial`. See [Lighting and Environment](Lighting-and-Environment).

## Terrain materials

An `SDFTerrain` is shaded by `SDFTerrainMaterial` instead of `SDFMaterial`: a height field needs several layers blended over its slopes and altitude, which a single material cannot express. The Add menu's **Terrain** preset adds `SDFTerrain`, `SDFTerrainMaterial` and `Shadows`. Three layers blend over the baked surface, so no splat map is needed: the cliff layer fades in as the normal tilts away from vertical and the snow layer accumulates with altitude, shedding most of itself on steep faces.

| Layer | Fields and defaults |
| --- | --- |
| Ground | `groundAlbedoMap`, `groundNormalMap`, `groundRoughnessMap`, `groundColor` (0.26, 0.30, 0.12), `groundTiling 12`, `groundNormalStrength 1`, `groundRoughness 0.92` |
| Cliff | `cliffAlbedoMap`, `cliffNormalMap`, `cliffRoughnessMap`, `cliffColor` (0.30, 0.30, 0.31), `cliffTiling 9`, `cliffNormalStrength 1`, `cliffRoughness 0.85`, `cliffStrataScale 1`, `cliffStart 0.15`, `cliffEnd 0.40` |
| Snow | `snowAlbedoMap`, `snowNormalMap`, `snowRoughnessMap`, `snowColor` (0.93, 0.95, 0.98), `snowTiling 7`, `snowNormalStrength 0.8`, `snowRoughness 0.45`, `snowStart 0.62`, `snowEnd 0.82`, `snowSlopeStart 0.45`, `snowOnCliff 0.25` |
| Detail | `macroVariation 0.3`, `macroScale 140` |

Each tiling is in world units covered by one albedo repeat, so smaller values repeat more; the terrain projection is its own (the ground tiles from above, the cliffs project along their faces with `cliffStrataScale` controlling how thin the strata read). A texture that is left unassigned falls back to its layer's color, so a terrain with no textures still shades with the three-tone palette. The cliff weight is `smoothstep(cliffStart, cliffEnd, 1 - normal.y)`; snow is `smoothstep(snowStart, snowEnd, altitude)` scaled by `smoothstep(snowSlopeStart, 0.95, normal.y)` between `snowOnCliff` and full coverage, and the two weights are normalized when they overlap.

A terrain with no `SDFTerrainMaterial` keeps the classic palette: its `SDFMaterial` (if any) supplies only the ground color and ground roughness, the cliff and snow layers keep their default colors, and there are no terrain textures or grass.

### Grass

`SDFTerrainMaterial` can also grow procedural grass blades over the ground layer. `grassEnabled` is **off** by default because it is the most expensive terrain feature: the blades are part of the terrain's SDF, so every raymarch step through the blade band evaluates the blade field.

| Field | Default | Meaning |
| --- | --- | --- |
| `grassEnabled` | false | Grow blades on the ground layer |
| `grassSpacing` | 0.22 | World distance between blades (smaller = denser) |
| `grassHeight` | 0.9 | Blade height in world units |
| `grassBladeShape` | `Crescent` | `Crescent` (broad curved blade) or `Ribbon` (thin tapered strip) |
| `grassBladeWidth` | 0.05 | `Ribbon` only: blade width |
| `grassBladeThickness` | 0.005 | Blade thickness across its flat side |
| `grassRadius` | 45 | Camera distance where the field has faded out entirely; the fade starts at 75% of it, and 0 disables the cutoff |
| `grassColorA` / `grassColorB` | green / dry olive | Fresh and old grass colors |
| `grassSlopeStart` / `grassSlopeEnd` | 0.92 / 0.66 | `normal.y` where grass starts thinning and is gone |
| `grassOnCliff` / `grassOnSnow` | 0 / 0.15 | Fraction of grass that survives on cliffs and through snow |
| `grassCastShadows` | false | Let the blades take part in the terrain's shadow march |

Grass follows the same layer weights as the material, fades out with distance, sways in the world's wind (`Environment.windDirection`), and optionally casts shadows. [Terrain System](Terrain-System) covers the remaining fields (wind, clump turn, sheen, occlusion, translucency, height variation and the height curve).

## Material assets

`.mat` files are recognized as material assets and loaded as JSON, but scene materials are configured on `SDFMaterial` and `SDFTerrainMaterial` components. There is no assignment path from a material asset to either component, or from a material asset to an entity, in the current editor.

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
Effects: Shadows, Reflections, Refractions (absorptionColor with alpha ~0.1, absorptionDistance 1)
```

The denoiser frosts the refraction channel in screen space; raise `refractionDenoisePasses` on the camera for a softer frost. See [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising).

### Emissive-looking object

Emissive maps are not sampled yet. To make a bright object, use a high `albedoColor` with low roughness and light it strongly, or use an area light near the surface.

## Limits

- Height/displacement and emissive maps are exposed on `SDFMaterial` and uploaded, but no shader samples them, and the height map does not displace the surface.
- Normal maps are sampled only by the exact shader; the voxel clipmap path uses the geometric normal.
- No material asset binding, material inheritance or node-based material graph.
- Textures are not streamed per mip on demand; the buffer rebuilds as a whole, and the Sampling import setting is not honoured.
- Mip selection is one level per hit estimated from depth, tiling and the albedo map's resolution, not anisotropic filtering. A material with no albedo map samples its other maps at mip 0.
- The voxel clipmap path samples the base mip only; it does not select a mip level.

See [Rendering API](Rendering-API) for `TextureSystem` and the DTO fields, and [Cameras and Post Processing](Cameras-and-Post-Processing) for tonemapping and post effects.
