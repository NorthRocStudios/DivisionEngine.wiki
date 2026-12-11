Components are the data half of the ECS. They are ordinary C# classes implementing `IComponent`, with plain public fields for state. There is no base class and no registration step: a class that implements `IComponent` is a component everywhere.

## The component contract

```csharp
using DivisionEngine;
using DivisionEngine.Components.FieldAttributes;

public class Health : IComponent
{
    [Range(0f, 100f)] public float current = 100f;
    public float max = 100f;
    [HideInEditor] public double lastDamageTime;

    public IComponent Clone() => new Health
    {
        current = current,
        max = max,
        lastDamageTime = lastDamageTime,
    };
}
```

Rules that matter in practice:

- **State belongs in public fields.** The Properties window, the world serializer and the undo system all use reflection over fields. Auto-properties and computed properties are not saved or shown.
- **`Clone()` must deep-copy.** Components are cloned for duplicate, undo, play-mode snapshots and world cloning. Copy every mutable field; give collections and arrays new instances.
- **Keep constructors parameterless and cheap.** Deserialization uses `Activator.CreateInstance` and then assigns fields. Field initializers define the defaults shown for newly added components.
- **One component per runtime type per entity.** `AddComponent(entity, new Derived())` stores it under `Derived`, not a base class.
- **Do not assume a world exists.** A component's constructor can run during deserialization, before it is attached to an entity.

## Field attributes

These attributes live in `DivisionEngine.Components.FieldAttributes` and change how the Properties window presents a field.

| Attribute | Effect |
| --- | --- |
| `[Tooltip("...")]` | Hover tooltip on the field |
| `[Header("...")]` | Section header above the field |
| `[Foldout("...")]` / `[Foldout("...", true)]` | Starts a collapsible group; the second argument sets initial expansion (collapsed by default) |
| `[EndFoldout]` | Marks the last field in the group; the marked field stays inside it |
| `[Space(10f)]` | Vertical gap before the field; `[Space]` uses 10 |
| `[Range(min, max)]` | Clamped slider |
| `[Min(value)]` / `[Max(value)]` | One-sided numeric limit |
| `[Color]` / `[Color(false)]` | Color picker for a `float3` or `float4`; `ShowAlpha = false` hides the alpha channel on a `float4` |
| `[Rotation]` / `[Rotation(true)]` | `float4` quaternion field shown as Euler angles; `true` means degrees (the default), `false` radians |
| `[DisplayName("...")]` | Label override |
| `[Multiline]` | Multi-line string editor |
| `[HideInEditor]` | Serialized but hidden from the inspector |

Foldouts group a long field list behind collapsible headers. A group starts at the field
marked `[Foldout]`, ends at the field marked `[EndFoldout]`, and closes early if the next
`[Foldout]` starts or the field list ends. The title comes from the attribute argument, or
from the field's `[Header]`, `[DisplayName]` or formatted field name when the title is
omitted. Groups do not nest. Expand/collapse state is remembered per component and entity
for the session.

```csharp
[Foldout("Color Correction", true)]
public float hueShift = 0f;
public float saturation = 1f;
[EndFoldout] public float contrast = 1f;

[Foldout("Vignette")]
public bool enableVignette = false;
[EndFoldout] public float vignetteIntensity = 0.5f;
```

## Inspector field types

The Properties window knows how to edit these field types:

- `float`, `int`, `bool`, `string`, `DateTime`
- `float2`, `float3`, `float4` (vectors, colors and rotations)
- `float4x4`
- any `enum`
- `AssetRef` and `AssetRef<T>`
- `Curve` (a compact thumbnail that opens the curve editor; see [Animation Curves](Animation-Curves))

Other field types are serialized but have no dedicated editor control.

## Asset references

Use `AssetRef<T>` instead of file paths:

```csharp
using DivisionEngine.Projects.Assets;

public class Decal : IComponent
{
    public AssetRef<TextureAsset> image = default;
    public float scale = 1f;

    public IComponent Clone() => new Decal { image = image, scale = scale };
}
```

`AssetRef<T>` stores the asset GUID (`ID`) and its expected `AssetType`. It resolves the live object through the project's `AssetManager`:

```csharp
TextureAsset? texture = decal.image.LoadedAsset;
bool ready = decal.image.IsLoaded;
bool assigned = !string.IsNullOrEmpty(decal.image.ID);
```

`AssetRef<T>` exposes `ExpectedType`; `new AssetRef<T>(id)` fills it from `AssetDatabase.GetAssetType<T>()` (a `default` struct has `AssetType.None`). Converting a non-generic `AssetRef` to `AssetRef<T>` throws `InvalidCastException` when the stored expected type does not match `T`; converting `AssetRef<T>` to `AssetRef` always succeeds and copies `ID` and `ExpectedType`. The non-generic `AssetRef` also has `IsValid()`, which only checks that `ID` is non-empty.

## Serialization format

World serialization stores each component as a `ComponentData` with a type name, assembly name and a `Dictionary<string, string>` of field values. The encoding is deliberately simple: vectors and matrices use the invariant culture; scalar values go through `ToString()` and `Parse` on the current culture.

| Type | Stored as |
| --- | --- |
| `float`, `int`, `uint`, `bool`, enum | `ToString()` / `Parse` |
| `float2` / `float3` / `float4` | `(x,y)` / `(x,y,z)` / `(x,y,z,w)` |
| `float4x4` | `(m00,m01,...,m33)`, row-major |
| `AssetRef` / `AssetRef<T>` | `(AssetRef:{guid}:{type})` |
| `Curve` | `(Curve:PreWrap:PostWrap:time,value,inTangent,outTangent,inWeight,outWeight,weightedMode;...)` |
| `string` | Raw text |
| `null` | `null` |

Notes:

- Every public and private **instance field** is written, except `readonly`, `static`, `const`, `[NonSerialized]` and compiler-generated backing fields.
- Deserialization looks the field up by name and sets only **public** fields. Private fields round-trip to disk but are not read back; keep serialized state public.
- Unknown field names log a warning and are skipped. A value that cannot be parsed, or whose field type has no parser, is logged and skipped, leaving that field at its default; this keeps older projects loadable.
- The serializer is the world format, not a general-purpose object serializer. For project metadata (`DivisionProject`) the engine uses `System.Text.Json`.

## Built-in components

| Category | Components |
| --- | --- |
| Scene | `Transform`, `Name`, `Player`, `Camera`, `EditorCamera`, `Environment`, `Enabled` |
| SDF | `SDFSphere`, `SDFBox`, `SDFRoundedBox`, `SDFTorus`, `SDFPyramid`, `SDFPlane`, `SDFCylinder`, `SDFCapsule`, `SDFCone`, `SDFMandelbulb`, `SDFMengerSponge`, `SDFMandelbox`, `SDFTerrain` |
| Materials and effects | `SDFMaterial`, `SDFTerrainMaterial`, `Shadows`, `Reflections`, `Refractions`, `VolumetricFog`, `PostProcessing` |
| Lights | `DirectionalLight`, `PointLight`, `AreaLight` |
| Audio | `AudioSource`, `AudioListener` |

`SDFTerrainMaterial` is the layered ground/cliff/snow material used by `SDFTerrain`. `CustomPostProcessComponent` is an abstract base class for user-defined post-process components rather than a concrete built-in component.

Defaults and field descriptions are on [ECS and Components](ECS-and-Components), [SDF Modeling](SDF-Modeling), [Materials and Textures](Materials-and-Textures), [Lighting and Environment](Lighting-and-Environment) and [Cameras and Post Processing](Cameras-and-Post-Processing).

## The Enabled component

`Enabled` switches an entity off without deleting it. The component is opt-in: an entity without `Enabled` is enabled, so worlds authored before it existed keep behaving as before.

```csharp
using DivisionEngine;
using DivisionEngine.Components;

uint id = W.CreateTransformEntity("Lamp");
W.AddComponent(id, new Enabled(false));       // hidden, lights off, audio silent

bool on = W.IsEntityEnabled(id);              // false
W.GetComponent<Enabled>(id)!.isEnabled = true; // on again
```

A disabled entity keeps every component and value, but the engine's own passes stop using it: the SDF renderer skips its objects, lights, camera, environment, fog and post-processing; `AudioSystem` stops its voice and clears its play-on-awake latch; icon rendering and terrain streaming skip it. Custom systems must call `World.IsEntityEnabled` themselves if they want the same behavior. `Enabled.isEnabled` defaults to `true`, and `World.IsEntityEnabled` treats a missing component as enabled.

## Working with components at runtime

```csharp
using DivisionEngine;
using DivisionEngine.Components.Lights;
using DivisionEngine.Components.SDFs.Primitives;
using DivisionEngine.MathUtilities;

uint id = W.CreateTransformEntity("Lamp");

// Add
W.AddComponent(id, new PointLight { intensity = 3f, radius = 12f });
W.AddComponent(id, new SDFSphere { radius = 0.25f });

// Read
if (W.HasComponent<PointLight>(id))
{
    PointLight light = W.GetComponent<PointLight>(id)!;
    light.color = ColorPalette.Gold;
}

// Remove
W.RemoveComponent<PointLight>(id);
```

## Singleton components

The Assets window's **New Singleton** template is a component that assigns itself to a static property when constructed, which gives other systems a global access point without searching the world:

```csharp
public class GameState : IComponent
{
    public static GameState? Instance { get; private set; }

    public int score;

    public GameState()
    {
        Instance = this;
    }

    public IComponent Clone() => new GameState { score = score };
}
```

Only create one entity with that component, and clear `Instance` if the world can be replaced while the old instance is still referenced.
