The ECS API is the core of the engine: a `World` owns entity IDs, component stores and systems. This page is the reference for those types; [ECS and Components](ECS-and-Components) explains how they fit together in the editor.

## World

`DivisionEngine.World` is a plain class, created with `new World("name")`. Its constructor immediately calls `RegisterAllSystems()`, so system instances exist as soon as the world does.

| Member | Signature | Notes |
| --- | --- | --- |
| Entities | `bool EntityExists(uint id)` | |
| | `uint CreateEntity()` / `uint CreateEntity(string name)` | The named overload adds a `Name` component |
| | `uint CreateTransformEntity()` / `CreateTransformEntity(string name)` | Adds `Transform` (and `Name`) |
| | `uint DuplicateEntity(uint source)` | Clones every component; returns the source ID if it does not exist |
| | `bool DestroyEntity(uint id)` | Removes the entity from every component store |
| | `string TryGetEntityName(uint id)` | Empty string when there is no `Name` component |
| | `bool AddEntityWithId(uint id, string? name = null)` | Used by serialization; refuses duplicate IDs |
| Components | `bool AddComponent<T>(uint entity, T component) where T : IComponent` | Returns false if the entity is missing or already has that runtime type |
| | `bool RemoveComponent<T>(uint entity)` / `RemoveComponent(uint entity, Type type)` | |
| | `T? GetComponent<T>(uint entity)` / `IComponent? GetComponent(uint entity, Type type)` | |
| | `List<IComponent> GetAllComponents(uint entity)` | |
| | `bool HasComponent<T>(uint entity)` / `HasComponent(uint entity, Type type)` | |
| | `void AddComponentFromData(uint entity, ComponentData data)` | Deserialization entry point |
| Queries | `IEnumerable<uint> Query<T>()` | Entities with that component |
| | `IEnumerable<uint> Query(params Type[] types)` | Entities with all listed types |
| | `IEnumerable<(uint, T)> QueryData<T>()` | |
| | `IEnumerable<(uint, T1, T2)> QueryData<T1,T2>()` | |
| | `IEnumerable<(uint, T1, T2, T3)> QueryData<T1,T2,T3>()` | |
| | `IEnumerable<(uint, IComponent[])> QueryData(params Type[] types)` | Array order matches `types` |
| Systems | `void RegisterAllSystems()` | Clears and rescans the app domain; deduplicates by `Type.FullName` |
| | `void RegisterNewSystems()` | Adds only system types not already registered; calls `Awake()` then `AppStart()` on the new ones |
| | `T? GetSystem<T>()` / `SystemBase? GetSystem(Type)` | `GetSystem(Type)` matches the exact type |
| | `bool HasSystem<T>()` / `HasSystem(Type)` | |
| Cloning | `World Clone()` | Deep-copies entities/components; preserves entity IDs; skips the editor camera |
| | `void RestoreFrom(World source)` | Restores entity/component state in place, preserving the live editor camera |
| | `Dictionary<Type, IComponent> GetClonedComponents(uint entity)` | |

Public state: `Name`, `entities` (`HashSet<uint>`), `NextEntityId`, `components` (`Dictionary<Type, Dictionary<uint, IComponent>>`) and `systems` (`List<SystemBase>`).

Behavior worth knowing:

- **Component keys are runtime types.** `AddComponent(entity, new DerivedThing())` is stored under `DerivedThing`, not its base class. One component per runtime type per entity.
- **Queries return snapshots.** They allocate and copy the matching IDs (or component tuples) under the world lock, so it is safe to iterate them while adding/removing entities and components. Result order is unspecified.
- **World cloning is what play mode uses.** `Clone()` preserves IDs so selection, undo history and per-entity caches survive a stop, and it deliberately excludes `EditorCamera.EditorCameraId`. Systems are not cloned; the new world registers its own.
- **Thread safety is partial.** Entity IDs and component stores are guarded by an internal lock. The system list and callback lists are not locked, so do not register systems while the render thread is running.

## IComponent

```csharp
public interface IComponent
{
    IComponent Clone();
}
```

`Clone()` must return a deep copy. The transform gizmo's duplicate command, the editor's undo system and play-mode snapshots all rely on it. See [Components API](Components-API) for the field and attribute rules.

## SystemBase

```csharp
public abstract class SystemBase
{
    public virtual int Priority => 0;
    public virtual void AppStart() { }
    public virtual void Awake() { }
    public virtual void Update() { }
    public virtual void EditorUpdate() { }
    public virtual void FixedUpdate() { }
    public virtual void Render() { }
    public virtual void Unload() { }
    public virtual void AppExit() { }
}
```

| Callback | When it runs |
| --- | --- |
| `AppStart` | Once per application, after the first world is loaded |
| `Awake` | When a world starts (and again for systems registered after a script reload) |
| `Update` | Every simulation frame |
| `FixedUpdate` | Every simulation frame, immediately after `Update` |
| `Render` | On the render thread, before the frame is dispatched |
| `EditorUpdate` | Every editor frame, including while play mode is stopped; not called in the player |
| `Unload` | When the world stops, is replaced, or the project closes |
| `AppExit` | Once when the application exits |

`Priority` sorts each callback list ascending; lower numbers run first. A system is only scheduled for callbacks it actually overrides, so a class that only overrides `Update` is not called for `Render` or `EditorUpdate`.

System discovery scans every non-dynamic assembly in the app domain. Script assemblies are included after a successful reload, which is why `RegisterNewSystems()` matches by full type name rather than by `Type` reference.

## EngineCore

Static scheduler and play-mode state.

| Member | Behavior |
| --- | --- |
| `bool IsRunning` / `IsPaused` / `IsInPlayMode` | Current state |
| `event Action<bool>? PlayModeChanged` | Fires on play enter/exit |
| `void Start()` | Sets running and calls `WorldManager.CurrentWorld.CallAwake()` |
| `void Stop()` | Clears running and calls `CallUnload()` |
| `void Pause()` / `Resume()` | Freeze/unfreeze simulation |
| `bool RunFrame(bool step = false)` | Calls `CallUpdate()` then `CallFixedUpdate()`; returns false when stopped or paused without `step` |
| `void SaveWorldState()` | Clones the current world into the play-mode backup |
| `void RestoreWorldState()` | Restores the backup into the current world |
| `void EnterPlayMode()` | Saves state, starts the engine, raises the event |
| `void ExitPlayMode()` | Stops, restores the saved world, raises the event |
| `void ResetPlayMode()` | Stops without restoring |

## WorldManager

Static registry of loaded worlds.

| Member | Behavior |
| --- | --- |
| `World? CurrentWorld` | The active world |
| `World? RequireCurrentWorld()` | Returns `CurrentWorld`, logging a warning when none is loaded |
| `World CreateDefaultWorld(bool makeCurrent)` | Builds the default demo scene (camera, sun, sphere, fractals, terrain, rounded box) |
| `void SetWorld(World)` / `bool SwitchWorld(string)` | Register or activate a world by name |
| `bool HasWorld(string)` / `World? GetWorld(string)` | Lookup |
| `bool RemoveWorld(string)` | Refuses to remove the current world |
| `void ClearAllWorlds()` | Stops the engine and drops every world reference |
| `void RestoreWorldState(World backup)` | Restores in place, rebinds the renderer, restarts if it was running |

## W

`DivisionEngine.W` is a static facade over `WorldManager.CurrentWorld` for the most common calls: `W.CreateEntity`, `W.CreateTransformEntity`, `W.AddComponent`, `W.GetComponent`, `W.HasComponent`, `W.Query`, `W.QueryData`, `W.GetSystem`, `W.DestroyEntity`, and so on. Every member dereferences `CurrentWorld!`, so it throws when no world is loaded; prefer `WorldManager.RequireCurrentWorld()` in code that runs outside a loaded project.

## Examples

Create an entity and attach components:

```csharp
using DivisionEngine;
using DivisionEngine.Components;
using DivisionEngine.Components.SDFs;
using DivisionEngine.Components.SDFs.Effects;
using DivisionEngine.Components.SDFs.Primitives;
using DivisionEngine.MathUtilities;

World world = WorldManager.CurrentWorld!;

uint id = world.CreateTransformEntity("Glowing Sphere");
world.AddComponent(id, new SDFSphere { radius = 1.5f });
world.AddComponent(id, new SDFMaterial { albedoColor = ColorPalette.Cyan, roughness = 0.25f });
world.AddComponent(id, new Shadows());
world.AddComponent(id, new Reflections());
```

Query and mutate:

```csharp
using DivisionEngine.Components;
using DivisionEngine.Components.Lights;
using DivisionEngine.MathLib;

foreach (var (id, transform, light) in W.QueryData<Transform, PointLight>())
{
    transform.position = transform.position.Add(new float3(0f, 0f, 1f));
    light.intensity = 2f;
}
```

Read a component defensively:

```csharp
if (W.HasComponent<Camera>(id))
{
    Camera camera = W.GetComponent<Camera>(id)!;
    camera.fieldOfView = 60f;
}
```

Manage play mode explicitly:

```csharp
EngineCore.EnterPlayMode();   // snapshot + start
EngineCore.Pause();
EngineCore.RunFrame(step: true);
EngineCore.ExitPlayMode();    // stop + restore
```
