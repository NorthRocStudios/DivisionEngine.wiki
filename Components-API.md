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
| `[Tooltip("...")]` | Hover text under the field |
| `[Header("...")]` | Section header above the field |
| `[Space(10f)]` | Vertical gap before the field |
| `[Range(min, max)]` | Clamped slider |
| `[Min(value)]` / `[Max(value)]` | One-sided numeric limit |
| `[Color]` / `[Color(false)]` | Color picker; `ShowAlpha = false` hides the alpha channel |
| `[Rotation]` / `[Rotation(true)]` | Quaternion field shown as Euler angles, in degrees by default |
| `[DisplayName("...")]` | Label override |
| `[Multiline]` | Multi-line string editor |
| `[HideInEditor]` | Serialized but hidden from the inspector |

## Inspector field types

The Properties window knows how to edit these field types:

- `float`, `int`, `bool`, `string`, `DateTime`
- `float2`, `float3`, `float4` (vectors, colors and rotations)
- `float4x4`
- any `enum`
- `AssetRef` and `AssetRef<T>`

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
bool assigned = decal.image.IsValid();
```

The implicit conversions between `AssetRef` and `AssetRef<T>` throw `InvalidCastException` if the expected asset type does not match.

## Serialization format

World serialization stores each component as a `ComponentData` with a type name, assembly name and a `Dictionary<string, string>` of field values. The encoding is deliberately simple and invariant-culture:

| Type | Stored as |
| --- | --- |
| `float`, `int`, `bool`, enum | `ToString()` / `Parse` |
| `float2` / `float3` / `float4` | `(x,y)` / `(x,y,z)` / `(x,y,z,w)` |
| `float4x4` | `(m00,m01,...,m33)`, row-major |
| `AssetRef` / `AssetRef<T>` | `(AssetRef:{guid}:{type})` |
| `string` | Raw text |
| `null` | `null` |

Notes:

- Every public and private **instance field** is written, except `readonly`, `static`, `const`, `[NonSerialized]` and compiler-generated backing fields.
- Deserialization looks the field up by name and sets only **public** fields. Private fields round-trip to disk but are not read back; keep serialized state public.
- Unknown field names and unparsable values log a warning and are skipped, which keeps older projects loadable.
- The serializer is the world format, not a general-purpose object serializer. For project metadata (`DivisionProject`) the engine uses `System.Text.Json`.

## Built-in components

| Category | Components |
| --- | --- |
| Scene | `Transform`, `Name`, `Player`, `Camera`, `EditorCamera`, `Environment` |
| SDF | `SDFSphere`, `SDFBox`, `SDFRoundedBox`, `SDFTorus`, `SDFPyramid`, `SDFPlane`, `SDFCylinder`, `SDFCapsule`, `SDFCone`, `SDFMandelbulb`, `SDFMengerSponge`, `SDFMandelbox`, `SDFTerrain` |
| Materials and effects | `SDFMaterial`, `Shadows`, `Reflections`, `Refractions`, `VolumetricFog`, `PostProcessing` |
| Lights | `DirectionalLight`, `PointLight`, `AreaLight` |
| Audio | `AudioSource`, `AudioListener` |

Defaults and field descriptions are on [ECS and Components](ECS-and-Components), [SDF Modeling](SDF-Modeling), [Materials and Textures](Materials-and-Textures), [Lighting and Environment](Lighting-and-Environment) and [Cameras and Post Processing](Cameras-and-Post-Processing).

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
