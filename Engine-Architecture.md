Division Engine ships as a runtime library and two hosts. The runtime is shared; the hosts differ in how they drive it.

| Assembly | Host | Notes |
| --- | --- | --- |
| `DivisionEngine.Core.dll` | runtime | ECS, rendering, projects/assets, audio, input, node graph, DSDF |
| `DivisionEngine.Editor.dll` | Avalonia editor | Embeds the renderer, runs the ECS on the UI thread, compiles scripts, hosts the CLI |
| `DivisionEngine.Player.dll` | Silk.NET window | Runs the ECS on a background task and the renderer on the main thread |

## Editor loop

```text
Avalonia UI thread
├── DispatcherTimer (8 ms)
│   ├── World.CallEditorUpdate()          (always)
│   └── EngineCore.RunFrame()             (only when running and not paused)
│         └── CallUpdate() → CallFixedUpdate()
└── UI / input events

Embedded render thread ("DivisionEmbeddedRenderer")
└── RenderFrame → World.CallRender() → SDFRenderSystem → GPU → readback
```

Startup in `App.OnFrameworkInitializationCompleted`:

1. Install the Roslyn compiler (`ScriptCompilationPipeline.SetCompiler`) and bridge shader-compile logs into the console.
2. Load editor settings and apply the shader-cache preferences.
3. Create the main window and its view model (which applies the startup layout).
4. Create the default world, call `CallAppStart()` and `CallAwake()`.
5. Start the dispatcher timer.
6. Create the input system with the 3D viewport unfocused.
7. Start `RenderPipeline.RunEmbedded` (60 FPS target) and subscribe Avalonia input.
8. If `--project <dir>` was passed, load that project once the window is open.

The renderer has no window in the editor: the Environment window embeds a `DivisionRenderView`, `RenderPipeline` renders offscreen on its thread, and `TryCopyEmbeddedFrame` copies the pixels into Avalonia.

## Player loop

```text
Main thread
├── RenderPipeline.Run()  →  World.CallRender() on every presented frame
└── Silk.NET input events

Background task
└── EngineCore.RunFrame()  →  CallUpdate() → CallFixedUpdate()
```

`GameStartup.Main` parses the project path, loads the project (or a default world), calls `CallAppStart()`, enters play mode and starts both loops. The renderer owns the window and presents directly through OpenGL; there is no editor camera, gizmo or editor window.

The player's engine task sleeps for `1000 / EngineSettings.MaxFPS` milliseconds when a limit is set, and for 8 ms otherwise. The renderer is VSync-bound.

## Lifecycle order

| Stage | Editor | Player |
| --- | --- | --- |
| World construction | `World` constructor → `RegisterAllSystems()` | same |
| App start | `CallAppStart()` for the startup world | `CallAppStart()` after the project loads |
| World start | `CallAwake()` after the default world and on project load | `CallAwake()` when play mode starts |
| Simulation | `Update()` then `FixedUpdate()` per tick | same |
| Editor-only | `EditorUpdate()` before `RunFrame`, even while stopped or paused | never |
| Render | `Render()` on the render thread | same |
| Stop/replace | `CallUnload()` on world stop/project close | `CallUnload()` on stop |
| Exit | `CallAppExit()` on application exit | `CallAppExit()` when the window closes |

`AppStart` is application-lifetime: the world runs it at most once per system type per process, keyed per loaded assembly, so replacing the world or hot-reloading scripts does not duplicate static event subscriptions. `World.ResetAppStartTracking()` runs on project close so reopening a project starts application-lifetime systems again. `Awake` is world-lifetime.

A system is only registered for callbacks it actually overrides, and each callback list is sorted by `Priority` ascending (equal priorities keep registration order). If a system throws, the world logs it, records it in that system's `SystemRuntimeStats`, and continues with the remaining systems. Systems that fail to construct are reported through `World.SystemLoadErrors` and listed in the editor's Systems window.

## Built-in systems

| System | Callbacks | Priority |
| --- | --- | --- |
| `TerrainSystem` | `Render`, `Unload` | -100 |
| `PropertiesRefreshSystem` (editor) | `EditorUpdate` | -100 |
| `HandlesInteractionSystem` (editor) | `Awake`, `EditorUpdate`, `Unload` | -10 |
| `SettingsSystem` | `AppStart`, `EditorUpdate`, `AppExit` | 0 |
| `TextureSystem` | `Awake`, `Render`, `Unload` | 0 |
| `SDFRenderSystem` | `Render` | 0 |
| `TimeSystem` | `Awake`, `Render` | 0 |
| `IconRendererSystem` | `Awake`, `EditorUpdate`, `Unload` | 0 |
| `DOFAutofocusSystem` | `EditorUpdate`, `Update` | 0 |
| `PlayerSystem` | `Update` | 0 |
| `AudioSystem` | `Awake`, `Update`, `Unload`, `AppExit` | 100 |
| `InputSystemUpdateSystem` | `EditorUpdate`, `FixedUpdate` | 1000 |

The editor also registers `EditorCameraSystem`, `EditorControlsSystem`, `EntitySelectionSystem`, `AutosaveProjectSystem`, `NotificationsSystem`, `RenderWindowManagementSystem`, `ShaderCompileTaskSystem` and `ShaderPreloadSystem`. `CameraSystem` derives from `SystemBase` but only provides static helpers, so it is never scheduled.

## Play mode and world snapshots

Play mode is the same code path in the editor and the player:

1. `EngineCore.EnterPlayMode()` clones the current world into a backup (`SaveWorldState`), calls `Start()` (which calls `Awake`), sets `IsInPlayMode` and raises `PlayModeChanged`.
2. `World.Clone()` deep-copies components, preserves entity IDs and skips the editor camera.
3. Stopping calls `Stop()` (`Unload`) and `WorldManager.RestoreWorldState`, which restores components in place, rebinds the renderer and restarts if it was running.
4. The editor also clears undo history and selection on stop because component instances were replaced.

In the editor, `EditorCameraSystem` swaps active cameras: gameplay cameras are active during unpaused play, the editor camera otherwise. The player has no editor camera and enters play mode immediately.

## Render data flow

```text
Components (Transform, SDF*, materials, lights, environment)
        │
        ▼
SDFRenderSystem.Render()
        │  SDFWorldDTO, SDFObjectDTO[], SDFLightDTO[]
        ▼
RenderPipeline.RenderFrame()
        │  texture buffer, terrain buffers, DTO uploads
        ▼
SDFShader3D (Execute / ExecuteReflection / ExecuteRefraction)
        │  raymarch + shading + reflections/refractions/shadows
        ▼
CTSS follow-up kernels (ExecuteEdge, ExecuteSer) when enabled
        ▼
Denoise + temporal + resolve (ACES)
        ▼
Post-processing (DOF, FXAA, blur, grading, bloom, chromatic, vignette)
        ▼
Custom post-process effects (per camera, after the built-in chain)
        ▼
float4[] pixels → OpenGL presentation / Avalonia blit
```

The SDF pass is a single compute dispatch over a checkerboard (half the pixels per frame by default); reflection and refraction are two further dispatches that rebuild the primary hit from the G-buffer. The denoiser and temporal history reconstruct the secondary channels; see [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising). Shader compilation is cached on disk and can take minutes on the first cold run; see [Rendering Pipeline](Rendering-Pipeline).

## Editor vs player

| Area | Editor | Player |
| --- | --- | --- |
| UI | Avalonia shell, dockable windows | None |
| Camera | Editor fly camera, or gameplay cameras in play mode | Gameplay cameras only |
| Editor callbacks | `EditorUpdate` runs | Not called |
| Scripts | Roslyn compiles `Assets` on load and on change | No script compiler is installed; projects run with engine components/systems |
| Play state | Optional, snapshot/restore | Always playing |
| Command line | `--cli <command>` headless tools, or `--project <dir>` to open a project | `--project <dir>`, `-p <dir>`, a directory, or a `.divp` path |
| Rendering | Embedded offscreen + Avalonia blit | Windowed OpenGL presentation |

The script difference is a current limitation of the player executable, not an API design rule: the compiler is installed by the editor host. See [Scripting](Scripting).

## Settings, logs and caches

| Path | Contents |
| --- | --- |
| `%AppData%\DivisionEngine\EngineSettings.json` | Resolution, VSync, checkerboard, voxel settings, Max FPS, mouse sensitivity, script reload flags |
| `%AppData%\DivisionEngine\EditorSettings.json` | Auto save, recent projects, handle scale, grid, shader cache toggles |
| `%AppData%\DivisionEngine\EditorLayouts.json` | Named custom editor layouts (user-level, shared by every project) |
| `%LocalAppData%\DivisionEngine\ShaderCache` | Compiled shader bytecode |
| `%LocalAppData%\DivisionEngine\Logs` | Rotating editor/player logs |

Environment switches used by the renderer and CLI:

- `DIVISION_DISABLE_SHADER_CACHE=1` - recompile every shader instead of reading the cache.
- `DIVISION_SDF_SHADER_OD=1` - keep the fast SDF variant and skip the background optimized build.
- `DIVISION_SDF_SHADER_OPT=1` - compile the optimized SDF variant directly.
- `DIVISION_SHADER_HLSL_OVERRIDE=SDFShader3D=<file.hlsl>` - render a dumped HLSL instead of the translated shader.
- `DIVISION_VOXEL_SHADER_SKIP_OPT=1` - compile the voxel shader without optimization.
- `DIVISION_LOG_PRESENT=1` - log a one-shot readback of the presented frame.
- `DIVISION_EDITOR_AA=ctss|fxaa|none` - force the editor camera's anti-aliasing mode at startup.

## Threading rules

- The ECS world guards entity and component stores with an internal lock; queries return snapshots.
- The renderer serialises GPU access with `RenderPipeline.SyncLock`. Systems' `Render` runs on the render thread.
- Do not create or dispose GPU resources from `Update`. Create persistent buffers in `Awake` or lazily on the render thread, and wrap shared GPU access in `SyncLock`.
- `RenderPipeline` catches exceptions thrown by `CallRender` and drops the frame rather than crashing the editor.

See [Rendering API](Rendering-API) for the renderer surface and [Projects and Assets](Projects-and-Assets) for how a project is loaded.
