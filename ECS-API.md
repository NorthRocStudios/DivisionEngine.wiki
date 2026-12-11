The ECS API is the core of the engine: a `World` owns entity IDs, component stores and systems. This page is the reference for those types; [ECS and Components](ECS-and-Components) explains how they fit together in the editor.

## World

`DivisionEngine.World` is a plain class, created with `new World("name")`. Its constructor immediately calls `RegisterAllSystems()`, so system instances exist as soon as the world does.

| Member | Signature | Notes |
| --- | --- | --- |
| Entities | `bool EntityExists(uint id)` | |
| | `uint[] GetEntityIds()` | Snapshot of every entity ID, safe to enumerate while the world changes |
| | `Dictionary<Type, int> GetComponentTypeCounts()` | Snapshot of how many entities own each component type |
| | `uint CreateEntity()` / `uint CreateEntity(string name)` | The named overload adds a `Name` component |
| | `uint CreateTransformEntity()` / `uint CreateTransformEntity(string name)` | Adds `Transform` (and `Name`) |
| | `uint DuplicateEntity(uint source)` | Clones every component; returns the source ID if it does not exist |
| | `bool DestroyEntity(uint id)` | Removes the entity from every component store |
| | `string TryGetEntityName(uint id)` | Returns `Name.name`, or an empty string when there is no `Name` component; `Name.name` itself may be null |
| | `bool AddEntityWithId(uint id, string? name = null)` | Used by serialization; refuses duplicate IDs and advances `NextEntityId` past `id` |
| Diagnostics | `IReadOnlyList<string> SystemLoadErrors` | Up to 50 discovery, instantiation or callback-inspection messages; the editor's Systems window surfaces them |
| Components | `bool AddComponent<T>(uint entity, T component) where T : IComponent` | Returns false if the entity is missing or already has that runtime type |
| | `bool RemoveComponent<T>(uint entity)` / `RemoveComponent(uint entity, Type type)` | |
| | `T? GetComponent<T>(uint entity)` / `IComponent? GetComponent(uint entity, Type type)` | Exact runtime type only; a base-class or interface request returns null |
| | `List<IComponent> GetAllComponents(uint entity)` | Allocates a list of every component on the entity |
| | `void GetComponentsAssignableTo<T>(uint entity, List<T> results) where T : class, IComponent` | Appends matches for a base class or interface; does not clear `results` |
| | `bool HasComponent<T>(uint entity)` / `HasComponent(uint entity, Type type)` | |
| | `bool IsEntityEnabled(uint entity)` | False only when the entity owns an `Enabled` component with `isEnabled == false` |
| | `void AddComponentFromData(uint entity, ComponentData data)` | Deserialization entry point |
| Queries | `IEnumerable<uint> Query<T>()` | Entities with that component |
| | `IEnumerable<uint> Query(params Type[] types)` | Entities with all listed types; an empty list returns nothing |
| | `IEnumerable<(uint, T)> QueryData<T>()` | |
| | `IEnumerable<(uint, T1, T2)> QueryData<T1,T2>()` | |
| | `IEnumerable<(uint, T1, T2, T3)> QueryData<T1,T2,T3>()` | |
| | `IEnumerable<(uint, IComponent[])> QueryData(params Type[] types)` | Array order matches `types` |
| Systems | `void RegisterAllSystems()` | Clears and rescans the app domain; searches the current script load context first and deduplicates by `Type.FullName` |
| | `void RegisterNewSystems()` | Adds missing system types, removes stale script systems and replaces recompiled same-name systems; calls `Awake()` then `AppStart()` on the new instances |
| | `static void ResetAppStartTracking()` | Forgets which system types have run `AppStart`; `ProjectManager.CloseProject()` calls it |
| | `T? GetSystem<T>()` / `SystemBase? GetSystem(Type)` | `GetSystem(Type)` matches the exact type |
| | `bool HasSystem<T>()` / `HasSystem(Type)` | |
| Callbacks | `void CallAppStart()` / `CallAwake()` / `CallUpdate()` / `CallEditorUpdate()` / `CallFixedUpdate()` / `CallUnload()` / `CallAppExit()` / `CallRender()` | Invokes that callback on its scheduled systems; `CallAppStart()` only runs systems that have not claimed `AppStart` yet |
| Cloning | `World Clone()` | Deep-copies entities/components; preserves entity IDs; skips the editor camera; names the copy `<world>_Copy` |
| | `void RestoreFrom(World source)` | Restores entity/component state in place, preserving the live editor camera |
| | `Dictionary<Type, IComponent> GetClonedComponents(uint entity)` | Cloned components keyed by runtime type |

Public state: `Name`, `entities` (`HashSet<uint>`), `NextEntityId`, `components` (`Dictionary<Type, Dictionary<uint, IComponent>>`), `systems` (`List<SystemBase>`) and the read-only `SystemLoadErrors` list.

Behavior worth knowing:

- **Component keys are runtime types.** `AddComponent(entity, new DerivedThing())` is stored under `DerivedThing`, not its base class. One component per runtime type per entity, and `GetComponent<T>` / `HasComponent<T>` look up exactly `typeof(T)`; use `GetComponentsAssignableTo<T>` to find a base class or interface.
- **Queries return snapshots.** They allocate and copy the matching IDs (or component tuples) under the world lock, so it is safe to iterate them while adding/removing entities and components. Result order is unspecified. `GetEntityIds` and `GetComponentTypeCounts` also return snapshots; `GetComponentsAssignableTo` appends matches to a caller-owned list.
- **Disabled entities are still normal entities.** `Enabled` is an opt-in component: an entity without one is enabled. `IsEntityEnabled` returns false only when the entity owns `Enabled` with `isEnabled == false`, and the renderer, lights, camera selection, environment, fog, post-processing, audio, icons and terrain streaming skip disabled entities. See [Components API](Components-API).
- **World cloning is what play mode uses.** `Clone()` preserves IDs so selection, undo history and per-entity caches survive a stop, and it deliberately excludes the entity with `EditorCamera.EditorCameraId`. Systems are not cloned; the new world registers its own.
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
    public SystemRuntimeStats RuntimeStats { get; } = new();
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
| `AppStart` | Once per system type per loaded assembly, after the first world is loaded; a new script assembly counts as new, and closing the project clears the tracking |
| `Awake` | When a world starts (and again for systems registered after a script reload) |
| `Update` | Every simulation frame |
| `FixedUpdate` | Every simulation frame, immediately after `Update` |
| `Render` | On the render thread, before the frame is dispatched |
| `EditorUpdate` | Every editor frame, including while play mode is stopped; not called in the player |
| `Unload` | When the world stops, is replaced, or the project closes |
| `AppExit` | When the application exits; closing a project also calls it before the world's systems are dropped |

`Priority` sorts each callback list ascending; lower numbers run first. A system is only scheduled for callbacks it actually overrides, so a class that only overrides `Update` is not called for `Render` or `EditorUpdate`. The world matches overrides by exact parameterless method name, so an overload such as `Update(float)` is ignored.

System discovery scans the current script load context first, then every non-dynamic assembly in the app domain. Stale collectible script assemblies from an earlier compile are skipped. Script assemblies are included after a successful reload, which is why `RegisterNewSystems()` matches by full type name rather than by `Type` reference; it also removes systems from stale load contexts and replaces a same-name system when its assembly changed. Instantiation and callback-inspection failures are recorded in `SystemLoadErrors` instead of aborting the scan.

## System stats and exception isolation

`World` times every callback it dispatches and records the result on the system instance. `SystemBase.RuntimeStats` exposes:

| Member | Meaning |
| --- | --- |
| `FailureCount` | Number of callback invocations that threw |
| `LastError` / `LastErrorCallback` / `LastErrorUtc` | Text of the most recent exception, the callback that produced it, and its UTC timestamp |
| `GetCallCount(SystemCallback)` | Number of times one callback ran |
| `GetLastDuration(SystemCallback)` / `GetTotalDuration(SystemCallback)` | Stopwatch duration of the last or all invocations of one callback |
| `GetTotalCallCount()` | Total invocations across all eight callbacks |

`SystemCallback` names the eight callbacks: `AppStart`, `Awake`, `Update`, `EditorUpdate`, `FixedUpdate`, `Unload`, `AppExit`, `Render`. The editor's Systems window displays the per-callback call count and timings, plus an error badge when `FailureCount` is non-zero.

A callback that throws is logged and skipped; the remaining systems still run. The first failure, a changed exception message, and every 300th repeat are written to the log, so one broken system cannot flood the console. `World.SystemLoadErrors` separately collects failures during system discovery and instantiation (at most 50 entries) and is shown in the Systems window's issues banner.

## EngineCore

Static scheduler and play-mode state.

| Member | Behavior |
| --- | --- |
| `bool IsRunning` / `IsPaused` / `IsInPlayMode` | Current state |
| `event Action<bool>? PlayModeChanged` | Fires on play enter, exit and reset |
| `void Start()` | Sets running, clears paused and calls `WorldManager.CurrentWorld.CallAwake()`; no-op when already running |
| `void Stop()` | Clears running and paused and calls `CallUnload()`; no-op when not running |
| `void Pause()` / `Resume()` | Freeze/unfreeze simulation; both no-op when the engine is stopped |
| `bool RunFrame(bool step = false)` | Calls `CallUpdate()` then `CallFixedUpdate()`; returns false when stopped or paused without `step` |
| `void SaveWorldState()` | Clones the current world into the play-mode backup; warns when no world is loaded |
| `void RestoreWorldState()` | Restores the backup into the current world and drops the backup; warns when no backup exists |
| `void EnterPlayMode()` | Saves state, starts the engine, sets `IsInPlayMode`, raises the event; warns when already in play mode |
| `void ExitPlayMode()` | Stops, restores the saved world, clears `IsInPlayMode`, raises the event; warns when not in play mode |
| `void ResetPlayMode()` | Stops without restoring; only acts while in play mode |

`EnterPlayMode`/`ExitPlayMode` and `ResetPlayMode` are the only transitions that raise `PlayModeChanged`.

## WorldManager

Static registry of loaded worlds.

| Member | Behavior |
| --- | --- |
| `World? CurrentWorld` | The active world; settable only by the manager |
| `World? RequireCurrentWorld()` | Returns `CurrentWorld`, logging a warning when none is loaded |
| `World CreateDefaultWorld(bool makeCurrent)` | Builds the default demo scene (camera with post-processing and player, environment, sun, one sphere, terrain with `SDFTerrainMaterial`, rounded box) |
| `void SetWorld(World)` | Registers a world by `Name`, replacing an existing entry with the same name |
| `bool SwitchWorld(string)` | Stops the engine and makes the named world current |
| `bool HasWorld(string)` / `World? GetWorld(string)` | Lookup |
| `bool RemoveWorld(string)` | Removes a non-current world; returns false for the current world and throws for an unknown name |
| `void ClearAllWorlds()` | Stops the engine, clears the registry and sets `CurrentWorld` to null |
| `void RestoreWorldState(World backup)` | Restores in place, rebinds the renderer, and restarts the engine if it was running before the restore |

## W

`DivisionEngine.W` is a static facade over `WorldManager.CurrentWorld` for the most common calls: `W.CreateEntity`, `W.CreateTransformEntity`, `W.AddComponent`, `W.GetComponent`, `W.HasComponent`, `W.IsEntityEnabled`, `W.Query`, `W.QueryData`, `W.GetSystem`, `W.DestroyEntity`, and so on. It mirrors most of the entity, component, query and system members, including `W.RegisterNewSystems()` and `W.AddComponentFromData()`. It does not mirror `GetEntityIds`, `GetComponentTypeCounts`, `GetComponentsAssignableTo<T>`, `AddEntityWithId`, `GetComponent(uint, Type)`, `Clone`, `RestoreFrom`, `GetClonedComponents` or the `Call*` dispatchers; use `WorldManager.CurrentWorld` for those. Every member dereferences `CurrentWorld!`, so it throws `NullReferenceException` when no world is loaded; prefer `WorldManager.RequireCurrentWorld()` in code that runs outside a loaded project.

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
