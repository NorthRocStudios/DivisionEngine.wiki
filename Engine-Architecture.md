Division Engine ships as a runtime library and two hosts. The runtime is shared; the hosts differ in how they drive it.

| Assembly | Host | Notes |
| --- | --- | --- |
| `DivisionEngine` (`DivisionEngine.Core`) | runtime | ECS, rendering, projects/assets, audio, input, nodes |
| `DivisionEngine.Editor` | Avalonia editor | Embeds the renderer, runs the ECS on the UI thread, compiles scripts |
| `DivisionEngine.Player` | Silk.NET window | Runs the ECS on a background task and the renderer on the main thread |

## Editor loop

```text
Avalonia UI thread
├── DispatcherTimer (~8 ms)
│   ├── World.CallEditorUpdate()
│   └── EngineCore.RunFrame()  →  CallUpdate() → CallFixedUpdate()
└── UI / input events

Embedded render thread ("DivisionEmbeddedRenderer")
└── RenderFrame  →  World.CallRender()  →  SDFRenderSystem  →  GPU  →  readback
```

Startup in `App.OnFrameworkInitializationCompleted`:

1. Install the Roslyn compiler (`ScriptCompilationPipeline.SetCompiler`).
2. Load editor settings and apply the shader-cache preference.
3. Create the default world, call `CallAppStart()` and `CallAwake()`.
4. Start the dispatcher timer.
5. Create the input system.
6. Start `RenderPipeline.RunEmbedded`.
7. Subscribe Avalonia input to `InputSystem`.

The renderer has no window in the editor: `EnvironmentWindow` embeds a `DivisionRenderView`, `RenderPipeline` renders offscreen on its thread, and `TryCopyEmbeddedFrame` copies the pixels into Avalonia.

## Player loop

```text
Main thread
├── RenderPipeline.Run()  →  World.CallRender() on every presented frame
└── Silk.NET input events

Background task
└── EngineCore.RunFrame()  →  CallUpdate() → CallFixedUpdate()
```

`GameStartup.Main` parses the project path, loads the project (or the default world), calls `CallAppStart()`, enters play mode and starts both loops. The renderer owns the window and presents directly through OpenGL; there is no editor camera, gizmo or editor window.

The ECS loop targets roughly 60 Hz and the renderer is VSync-bound.

## Lifecycle order

| Stage | Editor | Player |
| --- | --- | --- |
| World construction | `World` constructor → `RegisterAllSystems()` | same |
| App start | `CallAppStart()` at editor startup | `CallAppStart()` after the project loads |
| World start | `CallAwake()` after the default world, and on project load | `CallAwake()` during project load, and again when play mode starts |
| Simulation | `Update()` then `FixedUpdate()` per tick | same |
| Editor-only | `EditorUpdate()` before `RunFrame` | never |
| Render | `Render()` on the render thread | same |
| Stop/replace | `CallUnload()` on world stop/project close | `CallUnload()` on stop |
| Exit | `CallAppExit()` on application exit | `CallAppExit()` when the window closes |

A system is only registered for callbacks it actually overrides, and each callback list is sorted by `Priority` ascending.

## Play mode and world snapshots

Play mode is the same code path in the editor and the player:

1. `EngineCore.EnterPlayMode()` clones the current world into a backup and starts the engine.
2. `World.Clone()` deep-copies components, preserves entity IDs and skips the editor camera.
3. Stopping calls `Stop()` and `WorldManager.RestoreWorldState`, which restores components in place, rebinds the renderer and restarts if it was running.
4. The editor also clears undo history and selection on stop because component instances were replaced.

In the editor, `EditorCameraSystem` swaps active cameras: the editor camera is active outside play, gameplay cameras are active during play. The player has no editor camera and enters play mode immediately.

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
SDFShader3D  (or VoxelSDFShader3D)
        │  raymarch + shading + reflections/refractions/shadows
        ▼
Denoise + resolve (ACES)
        ▼
Post-processing (DOF, FXAA, blur, grading, bloom, chromatic, vignette)
        ▼
float4[] pixels → OpenGL presentation / Avalonia blit
```

The SDF pass is a single compute dispatch over a checkerboard (half the pixels per frame by default). The denoiser and temporal history reconstruct the secondary reflection/refraction channels; see [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising). Shader compilation is cached on disk and can take minutes on the first cold run; see [Rendering Pipeline](Rendering-Pipeline).

## Editor vs player

| Area | Editor | Player |
| --- | --- | --- |
| UI | Avalonia shell, dockable windows | None |
| Camera | Editor fly camera, or gameplay cameras in play mode | Gameplay cameras only |
| Editor callbacks | `EditorUpdate` runs | Not called |
| Scripts | Roslyn compiles `Assets` on load and on change | No script compiler is installed; projects run with engine components/systems |
| Play state | Optional, snapshot/restore | Always playing |
| Project command line | `--cli <command>` headless tools | `--project <dir>`, `-p <dir>`, a directory, or a `.divp` path |
| Rendering | Embedded offscreen + Avalonia blit | Windowed OpenGL presentation |

The script difference is a current limitation of the player executable, not an API design rule: the compiler is installed by the editor host. See [Scripting](Scripting).

## Settings, logs and caches

| Path | Contents |
| --- | --- |
| `%AppData%\DivisionEngine\EngineSettings.json` | Resolution, VSync, checkerboard, voxel settings, max FPS, script reload flags |
| `%AppData%\DivisionEngine\EditorSettings.json` | Auto save, recent projects, handle scale, shader cache toggles |
| `%LocalAppData%\DivisionEngine\ShaderCache` | Compiled shader bytecode |
| `%LocalAppData%\DivisionEngine\Logs` | Rotating editor/player logs |

Environment switches used by the renderer and CLI:

- `DIVISION_DISABLE_SHADER_CACHE=1` - recompile every shader instead of reading the cache.
- `DIVISION_SDF_SHADER_OD=1` - skip the background optimized SDF compile.
- `DIVISION_LOG_PRESENT=1` - log a one-shot readback of the presented frame.

## Threading rules

- The ECS world guards entity and component stores with an internal lock; queries return snapshots.
- The renderer serialises GPU access with `RenderPipeline.SyncLock`. Systems' `Render` runs on the render thread.
- Do not create or dispose GPU resources from `Update`. Create persistent buffers in `Awake` or lazily on the render thread, and wrap shared GPU access in `SyncLock`.
- `RenderPipeline` catches exceptions thrown by `CallRender` and drops the frame rather than crashing the editor.

See [Rendering API](Rendering-API) for the renderer surface and [Projects and Assets](Projects-and-Assets) for how a project is loaded.
