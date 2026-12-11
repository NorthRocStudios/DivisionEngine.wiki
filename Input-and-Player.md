Input is a static polling API filled by the host: Avalonia forwards keyboard and pointer events in the editor, Silk.NET forwards them in the player. Gameplay code reads key and mouse state; it does not subscribe to events.

## InputSystem

`DivisionEngine.Input.InputSystem` is a singleton (`InputSystem.Instance`) created by each host. Its accessors are static, even though the state lives on that instance.

| Member | Meaning |
| --- | --- |
| `WorldViewportFocused` | Static gate; when false, gameplay/camera movement and mouse-look input is ignored |
| `MousePosition` | Pixel position in the render surface |
| `MouseUV` | Pointer position normalized to the render surface |
| `MouseDelta` | Movement since the previous update |
| `MouseUVDelta` | Normalized movement |
| `ScrollDelta` | Wheel delta |
| `IsPressed(KeyCode)` | Key held this frame |
| `IsMousePressed(MouseCode)` | Mouse button held |
| `IsCtrlPressed()` / `IsAltPressed()` / `IsShiftPressed()` | Modifier helpers |
| `SetKeyDown` / `SetKeyUp` / `SetMouseKeyDown` / `SetMouseKeyUp` | Host input injection |
| `SetMousePosition` / `SetRelativeMousePosition` / `SetMouseWheel` | Host pointer injection |
| `ConsumeMouseUVDelta()` | Reads the accumulated UV delta and clears it in one step |
| `AccumulateMouseUVDelta(float2)` | Adds host-reported relative movement; the render view uses it for captured look |
| `InvokeInputUpdate()` | Clears per-frame deltas |

`KeyCode` covers letters, digits, function keys, modifiers, editing keys, arrows, punctuation, numpad and a few system keys. `MouseCode` covers left/middle/right, buttons 4–12 and `Unknown`.

`WorldViewportFocused` defaults to true, so player builds accept input immediately. The editor sets it false at startup and toggles it from `DivisionRenderView.GotFocus`/`LostFocus`, so typing in a text field cannot move the editor or player camera; `EditorCameraSystem` and `PlayerSystem` both return early while it is false.

Deltas are cleared by `InputSystemUpdateSystem`: in `EditorUpdate` while editing and while a play session is paused, and in `FixedUpdate` while in play mode. Read input from `Update` or later; reading before the update system runs gives the previous frame's deltas. Drag-to-look code should call `ConsumeMouseUVDelta()` rather than read `MouseUVDelta`, because the frame that normally clears the delta is skipped while the engine is paused and a stale delta would be re-applied every frame.

```csharp
using DivisionEngine.Input;

if (InputSystem.IsPressed(KeyCode.E) && !InputSystem.IsCtrlPressed())
{
    // interact
}

float2 mouse = InputSystem.MouseUV;
```

## Editor camera

The editor's free camera is an entity with `Transform`, `Camera` and `EditorCamera`. `EditorCameraSystem` runs in `EditorUpdate`: while editing, or while a play session is paused, it ensures that entity exists, deactivates gameplay cameras and handles camera input; during play it reactivates the gameplay cameras and deactivates the editor camera. The editor camera entity is created on demand at a fixed ID, copying the transform of the first existing camera.

Camera input is ignored unless the 3D viewport has keyboard focus (`InputSystem.WorldViewportFocused`).

| Input | Action |
| --- | --- |
| `W`/`A`/`S`/`D`, arrows | Move along the camera's forward/right axes |
| `Q`/`E`, Page Down/Page Up | Move down/up along the camera's up axis |
| `Shift` | Sprint (`sprintMultiplier`) |
| Right mouse drag | Look; sensitivity is `EditorCamera.mouseSensitivity × EngineSettings.MouseSensitivity` |
| Mouse wheel | Scale `movementSpeed` by 5% per notch |

`EditorCamera` defaults are `movementSpeed` 10, `mouseSensitivity` 2 and `sprintMultiplier` 2. Look uses the delta accumulated by `DivisionRenderView` and consumed with `ConsumeMouseUVDelta()`; pitch is applied around the camera's local right axis and yaw around world up, so the view never rolls. Pointer input for the embedded viewport is routed by `DivisionRenderView`, which captures the pointer and re-centers the cursor during right-drag look on Windows.

## Editor loop and viewport

The editor does not open a render window. `App.StartRenderer` creates one `RenderPipeline` and calls `RunEmbedded(60)`, which renders into the surface the docked render view displays. The ECS side runs on a `DispatcherTimer` at half the 16 ms editor frame constant (about 8 ms): every tick calls `WorldManager.CurrentWorld.CallEditorUpdate()`, and calls `EngineCore.RunFrame()` only while the engine is running and not paused. Play mode therefore runs on the UI thread in the editor.

`DivisionRenderView` owns the viewport focus flag: attaching the view sets `WorldViewportFocused` to its focus state, `GotFocus`/`LostFocus` toggle it, and detaching clears it. The view also forwards its own key events. It forwards pointer movement with `SetMousePosition`/`SetRelativeMousePosition`; while right-drag look is active it captures the pointer, hides the cursor, accumulates the warped movement with `AccumulateMouseUVDelta`, and restores the cursor position on release. `App.SetupAvaloniaInput` forwards keyboard events window-wide as well, but camera movement still requires viewport focus.

## Player controls

The `Player` component marks an entity as locally controlled. `PlayerSystem` queries every `Transform` + `Player` pair in `Update`, reads the same keys as the editor camera and writes the entity's `Transform`. It does not require a `Camera`; an entity needs one only if it should also render through that view, and the whole system is skipped while the 3D viewport does not have focus.

| Field | Default | Meaning |
| --- | --- | --- |
| `movementSpeed` | 4 | Units per second |
| `mouseSensitivity` | 2 | Multiplied by the engine setting |
| `sprintMultiplier` | 2 | Shift multiplier |

Vertical movement is `Q`/`E` or Page Down/Page Up. Movement is frame-rate independent through `TimeSystem.DeltaTimeF`, and the wheel changes `movementSpeed` at runtime. Looking requires holding the right mouse button; yaw is applied around world up and pitch around the camera's local right axis, so the view never rolls.

The component also carries `demoCurve` (a `Curve`) and `matrixTest` (a `float4x4`) fields, which `PlayerSystem` does not read.

The default world's camera entity carries `Camera`, `PostProcessing` and `Player` together.

## Launching the player

`DivisionEngine.Player.exe` accepts:

```bash
DivisionEngine.Player.exe --project "C:\Projects\MyGame"
DivisionEngine.Player.exe -p "C:\Projects\MyGame"
DivisionEngine.Player.exe "C:\Projects\MyGame"
DivisionEngine.Player.exe "C:\Projects\MyGame\MyGame.divp"
```

`--project` and `-p` take the next argument as the path. A bare directory, or a `.divp` file, is only recognised as the first argument; a `.divp` path is reduced to its directory. If no path is given or the project fails to load, the player falls back to the default world. There is no windowed/headless switch: the player always opens a Silk.NET window sized from the engine settings.

`GameStartup.Main` is the entry point. In order, it creates the `InputSystem`, loads the project or default world, calls `CallAppStart` and enters play mode, starts the ECS loop on a background task, then creates the renderer on the main thread, binds the world and runs the window loop at 60 FPS unless `EngineSettings.MaxFPS` overrides it. Silk.NET keyboard and mouse handlers are attached when the renderer creates its input context; closing the window stops the engine loop and calls `CallAppExit`. The player never installs the Roslyn script compiler, so project scripts do not run there; see [Scripting](Scripting) for that difference. See [Engine Architecture](Engine-Architecture) for the frame loop details.

## Writing input-driven systems

```csharp
using DivisionEngine;
using DivisionEngine.Components;
using DivisionEngine.Input;
using DivisionEngine.Systems;

public class InteractSystem : SystemBase
{
    public override void Update()
    {
        if (!InputSystem.IsPressed(KeyCode.E)) return;

        // Find nearby interactables and act on the closest one.
        foreach (var (id, transform) in W.QueryData<Transform>())
        {
            // Distance checks, prompts and interaction go here.
        }
    }
}
```

Use `TimeSystem.DeltaTimeF` for frame-rate-independent movement, and `InputSystem.ConsumeMouseUVDelta()` for look or dragging. Reading `MouseUVDelta` directly is only safe when the update system runs every frame.

## Limits

- There is no gamepad, touch or gesture API; trackpad input arrives as ordinary pointer movement and scroll.
- Key bindings are fixed. The only input setting is mouse sensitivity.
- Input is polled, not event-driven. Code that needs edge-triggered behavior should track state between frames.
- The editor consumes some keys for shortcuts (`Delete`, `Ctrl+D`, `Ctrl+Z`, `Ctrl+Y`, `Ctrl+S`); see [Editor Overview](Editor-Overview).
