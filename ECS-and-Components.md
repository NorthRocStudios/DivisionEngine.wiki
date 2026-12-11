Division Engine uses an entity-component-system (ECS). A **world** owns entities, each entity is just a numeric ID, **components** are plain data objects attached to that ID, and **systems** are classes that iterate the components every frame. This page is about using that model in the editor; the exact API is in [ECS API](ECS-API).

## The model

```csharp
World world = WorldManager.CurrentWorld!;

uint id = world.CreateTransformEntity("Lamp");   // entity + Transform + Name
world.AddComponent(id, new PointLight());        // data
world.AddComponent(id, new SDFSphere());         // data
```

- Entities are `uint` IDs, not objects. There is no entity class and no hierarchy.
- Components are reference types implementing `IComponent`. They are stored per component type in a dictionary keyed by entity ID.
- Systems declare no list of entities. They query for component combinations at runtime with `W.QueryData<T...>()`.
- A world is created with a name and immediately registers every `SystemBase` subclass found in the loaded assemblies.

Because components are separate objects, a scene object is usually an entity with several components that work together. A typical SDF object is:

```
Transform + SDFSphere + SDFMaterial + Shadows + Reflections + Refractions
```

The transform positions it, the shape defines its distance field, the material shades it, and the effect components enable the features that need per-object data.

## Systems and the frame

A system derives from `SystemBase` and overrides only the callbacks it needs:

```csharp
using DivisionEngine;
using DivisionEngine.Components;
using DivisionEngine.MathLib;
using DivisionEngine.Systems;

public class BobSystem : SystemBase
{
    public override void Update()
    {
        float t = TimeSystem.TimeF;
        foreach (var (id, transform) in W.QueryData<Transform>())
        {
            if (!W.HasComponent<Bob>(id) || !W.IsEntityEnabled(id)) continue;
            transform.position = new float3(transform.position.x, 0.5f + math.sin(t) * 0.25f, transform.position.z);
        }
    }
}
```

Callbacks and order:

| Callback | When |
| --- | --- |
| `AppStart` | Once per application and system type; not repeated when the world is replaced |
| `Awake` | When the world starts (again for systems registered after a script reload) |
| `EditorUpdate` | Editor only; runs while stopped and while playing |
| `Update` | Every simulation frame |
| `FixedUpdate` | Every simulation frame, immediately after `Update` |
| `Render` | Render thread, before the frame is drawn |
| `Unload` | World stops or is replaced |
| `AppExit` | Application exits |

`Priority` sorts callbacks; lower numbers run first. Built-in systems use priorities to keep useful order: `TerrainSystem` runs at -100, `AudioSystem` at 100 (after transforms move), and `InputSystemUpdateSystem` at 1000. A system that throws is logged and skipped for that call; the rest of the world keeps running, and the error is recorded in its `RuntimeStats` (visible in the Systems window). Systems that fail to construct are reported through `World.SystemLoadErrors`.

## Turning entities off

`Enabled` is an opt-in component that switches an entity off without deleting it:

```csharp
W.AddComponent(id, new Enabled(false));   // hidden, unlit and silent
bool on = W.IsEntityEnabled(id);          // true unless the component says false
```

A disabled entity keeps all of its components and data. While it is off:

- `SDFRenderSystem` skips it, so it is not rendered and does not contribute a shape.
- Its lights are not gathered into the light buffer.
- Its `Camera`, `PostProcessing`, `Environment` and `VolumetricFog` components are ignored.
- `AudioSystem` stops/starts its voices as the state changes.
- `TerrainSystem` treats its terrain as absent.

Entities without the component are enabled, so worlds authored before `Enabled` existed behave exactly as they did. The editor exposes the same toggle in the World window's eye button, the Properties header checkbox and the component's own field row; all three write one undoable `ModifyFieldCommand`.

## Built-in components

### Scene and transforms

| Component | Purpose | Key fields (defaults) |
| --- | --- | --- |
| `Transform` | Position, rotation, scale | `position (0,0,0)`, `rotation` quaternion identity, `scaling (1,1,1)`; read-only `Forward/Back/Up/Down/Left/Right` |
| `Name` | Display name used by the World window | `name` |
| `Enabled` | Switches the entity on or off | `isEnabled true` |
| `Player` | Marks a camera as player-controlled | `movementSpeed 4`, `mouseSensitivity 2`, `sprintMultiplier 2` |
| `EditorCamera` | Marker for the editor's own camera | `movementSpeed 10`, `mouseSensitivity 2`, `sprintMultiplier 2` |
| `Camera` | Render settings for a camera | FOV 75, near 0.01, far 10000, ray steps, CTSS AA, denoise (see [Cameras and Post Processing](Cameras-and-Post-Processing)) |
| `Environment` | Sky, ambient, sun, clouds, wind | `skyType Solid`, colors, `ambientStrength 0.15`, atmosphere and cloud fields (see [Lighting and Environment](Lighting-and-Environment)) |

### SDF shapes

| Component | Fields (defaults) |
| --- | --- |
| `SDFSphere` | `radius 1` |
| `SDFBox` | `size (1,1,1)` |
| `SDFRoundedBox` | `size (1,1,1)`, `bevel 0.05` |
| `SDFTorus` | `wholeRadius 2`, `ringRadius 1` |
| `SDFPyramid` | `height 2` |
| `SDFPlane` | `normal (0,1,0)`, `height 1` |
| `SDFCylinder` | `height 3`, `radius 1` |
| `SDFCapsule` | `height 3`, `radius 1` |
| `SDFCone` | `cone (0.6,0.4)`, `height 3` |
| `SDFMandelbulb` | `power 8`, `iterations 6`, `bailout 2` |
| `SDFMengerSponge` | `size 1`, `holeScale 3`, `iterations 4` |
| `SDFMandelbox` | `scale -1.5`, `minRadius 0.5`, `foldLimit 1`, `iterations 8` |
| `SDFTerrain` | Height-field terrain, fixed or infinite (see [Terrain System](Terrain-System)) |

Every SDF object in a world is combined with a hard minimum, which is a union. Overlapping shapes merge; there is no subtraction, intersection or smooth-blend component in the world renderer. Build more complex forms by composing shapes visually, or by authoring them as a DSDF graph in the [Geometry Editor](Geometry-Editor) (a preview workflow; node graphs do not yet contribute geometry to the rendered scene).

### Materials and effects

| Component | Purpose |
| --- | --- |
| `SDFMaterial` | Albedo, metallic, roughness, IOR, AO, reflection budget, texture maps (see [Materials and Textures](Materials-and-Textures)) |
| `SDFTerrainMaterial` | Three-layer ground/cliff/snow terrain material and grass fields |
| `Shadows` | Cast/receive shadows; hard, soft, colored or caustic style |
| `Reflections` | Enable reflection rays, reflection shadows, bounce count |
| `Refractions` | Enable refraction, absorption color, recursion limits |
| `VolumetricFog` | Density, color, absorption, scattering and anisotropy (uploaded to the GPU, not yet sampled by a shader) |
| `PostProcessing` | Per-camera vignette, blur, bloom, DOF, ACES, curves, chromatic aberration and color grading |
| `CustomPostProcessComponent` | Base class for project-defined post effects (see [Custom Post-Process Effects](Custom-Post-Process-Effects)) |

### Lights

| Component | Fields (defaults) |
| --- | --- |
| `DirectionalLight` | `color` white, `intensity 1`; direction comes from the transform's forward (-Z) |
| `PointLight` | `color` white, `intensity 1`, `radius 10` |
| `AreaLight` | `color` white, `intensity 4`, `shape Sphere/Rectangle`, `radius 1.5`, `size (4,2)`, `range 50`, `samples 16`, `epsilon 0.05` |

`SpotLight` and `RectangleLight` are placeholders in the current source, not usable components. Rectangle emitters are `AreaLight` with `shape = Rectangle`.

### Audio

| Component | Fields (defaults) |
| --- | --- |
| `AudioSource` | `clip`, `playOnAwake true`, `volume 1`, `pitch 1`, `loop false`, `mute false`, `spatial true`, `minDistance 1`, `maxDistance 50`, `rolloff Inverse` |
| `AudioListener` | `volume 1` |

See [Audio](Audio).

## Presets created by the editor

**Add** and the World window create entities with sensible component sets:

| Preset | Components added |
| --- | --- |
| Empty Entity | `Name` |
| Empty Transform | `Name`, `Transform` |
| Camera | `Transform`, `Camera`, `Player` |
| Environment | `Environment` |
| Directional / Point / Area Light | `Transform` + the light component |
| SDF primitives | `Transform`, the primitive, `SDFMaterial`, `Shadows` |
| SDF fractals (World window only) | Same, plus a uniform scale of 1.75 |
| Terrain | `Transform`, `SDFTerrain`, `SDFTerrainMaterial`, `Shadows` |
| Audio Source / Listener | `Transform` + the audio component (World window **Audio** submenu) |

These are the same `DefaultEntities` helpers the Add menu uses, so every preset is undoable and selects the new entity. Every preset also adds a `Name`. None of them adds an `Enabled` component; add it from the Add Component menu when an entity should be switchable.

## Queries

Queries are the only way systems get entities:

```csharp
// IDs only
foreach (uint id in W.Query<SDFSphere>()) { }

// One component with data
foreach (var (id, light) in W.QueryData<PointLight>()) { }

// Conjunction: entities that have all three
foreach (var (id, transform, camera, post) in W.QueryData<Transform, Camera, PostProcessing>())
{
    // ...
}
```

Multi-type queries return only entities that have every requested component. Results are snapshots, so adding/removing entities during iteration does not invalidate the loop. The order is unspecified. Queries do not filter disabled entities: the renderer, audio and terrain systems test `W.IsEntityEnabled(id)` themselves, and gameplay systems should do the same when an entity can be switched off.

## Component field rules

Components expose their state as public fields. The inspector and serializer both use reflection over fields; auto-properties are ignored.

```csharp
public class Spin : IComponent
{
    [Range(0f, 10f)] public float speed = 1f;
    [Tooltip("Axis to rotate around")] public float3 axis = new float3(0, 1, 0);

    public IComponent Clone() => new Spin { speed = speed, axis = axis };
}
```

Use `[Header]`, `[Foldout]`/`[EndFoldout]`, `[Range]`, `[Tooltip]`, `[Color]`, `[Rotation]`, `[Multiline]`, `[DisplayName]` and `[HideInEditor]` to shape the Properties window. `[NonSerialized]` keeps a field out of the save file. `Curve` fields get a thumbnail and a popup editor; see [Animation Curves](Animation-Curves). See [Components API](Components-API) for the full attribute table and the serialization format.

## Worlds, cloning and play mode

- `WorldManager.CurrentWorld` is the active world. `WorldManager.CreateDefaultWorld` builds the demo scene; projects replace it on load.
- `World.Clone()` deep-copies components, preserves entity IDs, and excludes the editor camera. Play mode uses it to snapshot and restore the scene.
- `World.RestoreFrom` restores state in place, so references to the world stay valid while component instances are replaced.
- `WorldManager.SwitchWorld(name)` registers and activates another world; `ClearAllWorlds()` releases everything on project close.

Scripts are ordinary components and systems in the project's `Assets` folder. See [Scripting](Scripting) for how they compile and reload.
