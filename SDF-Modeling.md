Division Engine renders a scene by evaluating signed distance fields (SDFs). Every shape is a mathematical function that returns the distance from a point to its surface; the renderer walks a ray through the scene with those distances instead of testing triangles.

## Scene model

A world's SDF is the **union** of every entity that carries a shape component:

```text
sceneDistance(p) = min(distanceSphere(p), distanceBox(p), distanceTerrain(p), ...)
```

- Overlapping shapes merge. There is no subtraction, intersection or smooth-blend component in the current editor; a cut-out or smooth transition would require a new engine-side primitive or operator.
- Each shape is evaluated independently in its local space, then transformed into world space.
- The closest object's material and effect data shade the hit.
- Bounding spheres reject objects that a ray cannot hit; planes and terrain use an effectively infinite radius.

## Anatomy of an SDF object

An entity needs a `Transform` and one shape component:

```
Transform
SDFSphere
SDFMaterial     (optional; otherwise a magenta default is used)
Shadows         (optional)
Reflections     (optional)
Refractions     (optional)
```

Only one shape component is meaningful per entity. Two primitive components on one entity produce two overlapping objects with the same entity ID.

The Add menu creates primitives with `Transform`, `SDFMaterial` and `Shadows`; fractals add a 1.75 uniform scale; terrain adds the material and shadow components too.

## Transforms

| Field | Meaning |
| --- | --- |
| `position` | World position of the shape's origin |
| `rotation` | Unit quaternion; the inspector edits it as Euler angles in degrees |
| `scaling` | Per-axis scale |

The shader transforms the ray into object space, evaluates the primitive, then converts the distance back. It uses the reciprocal of the scale and the smallest scale component by design; this is fast but means **non-uniform scaling makes distances approximate**. Prefer uniform scale for exact distance fields and predictable shadows, ambient occlusion and CTSS behavior.

Rotation is a quaternion (`float4`). The editor's rotation field edits yaw/pitch/roll in degrees, the same convention as `Quaternion.CreateFromYawPitchRoll`.

## Primitives

| Component | Fields | Notes |
| --- | --- | --- |
| `SDFSphere` | `radius = 1` | Exact sphere |
| `SDFBox` | `size = (1,1,1)` | Axis-aligned box |
| `SDFRoundedBox` | `size = (1,1,1)`, `bevel = 0.05` | Box with rounded edges |
| `SDFTorus` | `wholeRadius = 2`, `ringRadius = 1` | Torus lies in the XZ plane |
| `SDFPyramid` | `height = 2` | Four-sided pyramid |
| `SDFPlane` | `normal = (0,1,0)`, `height = 1` | Infinite plane; `normal` is in object space |
| `SDFCylinder` | `height = 3`, `radius = 1` | Vertical cylinder |
| `SDFCapsule` | `height = 3`, `radius = 1` | Vertical capsule |
| `SDFCone` | `cone = (0.6,0.4)`, `height = 3` | Bound approximation of a cone |

Cylinder, capsule and cone are deliberately vertical, fixed-orientation approximations for performance; rotate the entity to orient them.

`SDFPlane` is infinite, so it also defines a ground/backdrop without a finite edge.

## Fractals

| Component | Fields | Notes |
| --- | --- | --- |
| `SDFMandelbulb` | `power = 8`, `iterations = 6`, `bailout = 2` | Power-8 mandelbulb |
| `SDFMengerSponge` | `size = 1`, `holeScale = 3`, `iterations = 4` | Iterated Menger sponge |
| `SDFMandelbox` | `scale = -1.5`, `minRadius = 0.5`, `foldLimit = 1`, `iterations = 8` | Mandelbox |

Fractals use conservative distance estimators rather than true Eikonal SDFs. They render correctly but their distances underestimate the surface, which costs extra ray steps and changes how shadows and ambient occlusion converge. CTSS detects them and falls back to a single primary sample for those pixels.

## Terrain

`SDFTerrain` is a height-field solid rather than a primitive. It evaluates `y = height(x, z)` inside the raymarcher, supports fixed and infinite modes, procedural erosion and two reconstruction filters. It has its own page: [Terrain System](Terrain-System).

## Materials and effects

Materials are per object; there is no shared material asset binding yet. The `SDFMaterial` component supplies albedo, metallic, roughness, IOR, ambient occlusion, reflection cutoff and texture maps. `Shadows`, `Reflections` and `Refractions` add the corresponding effects; `SDFMaterial` alone is enough for a diffuse object.

See [Materials and Textures](Materials-and-Textures) and [Lighting and Environment](Lighting-and-Environment).

## Authoring tips

- **Use the Add menu presets** and edit fields in the Properties window; every change is undoable.
- **Overlap shapes to build forms.** Union is the only combination operator, so a "hole" is made by choosing shapes that do not cover it, not by subtracting.
- **Keep scale uniform** unless you accept approximate distances. A non-uniformly scaled sphere behaves like a stretched ellipsoid but its distance values are only conservative.
- **Use `stepBias`** on `SDFMaterial` (0.1–1.5) when a shape shows banding or artefacts: lower values take smaller steps and cost more; higher values take larger steps and can overshoot.
- **Watch object count.** Every object is evaluated per ray step for every ray; the bounding-sphere test is the main early-out.
- **Infinite planes and terrain** are never culled, so place them deliberately.
- **Fractals are expensive.** Reduce iterations before increasing ray steps if a scene is slow.

## Example: a floating object

1. **Add → Sphere**.
2. Set `Transform.position` to `(0, 2, 0)`.
3. Set `SDFSphere.radius` to `1.2`.
4. Set `SDFMaterial.albedoColor` to a color, `metallic` to 1 and `roughness` to 0.15.
5. Add **Reflections** to the entity.
6. Select the camera and enable **Denoise** if the reflection is noisy.

The same object in code:

```csharp
using DivisionEngine;
using DivisionEngine.Components.SDFs;
using DivisionEngine.Components.SDFs.Effects;
using DivisionEngine.Components.SDFs.Primitives;
using DivisionEngine.MathUtilities;

uint id = W.CreateTransformEntity("Chrome Sphere");
W.AddComponent(id, new SDFSphere { radius = 1.2f });
W.AddComponent(id, new SDFMaterial
{
    albedoColor = ColorPalette.Silver,
    metallic = 1f,
    roughness = 0.15f,
});
W.AddComponent(id, new Shadows());
W.AddComponent(id, new Reflections());
```

## Current limits

- Union only; no CSG subtraction/intersection or smooth blend.
- Imported model files (`.obj`, `.fbx`, `.gltf`) are stored as SDF assets but are not converted into SDF geometry; scenes are built from components.
- Non-uniform scale and fractal estimators produce conservative distances.
- Objects are not hierarchical: there is no parent/child transform.
- Every object is uploaded every frame; very large scenes are bound by object evaluation cost.

See [Rendering Pipeline](Rendering-Pipeline) for how the scene is traced and shaded.
