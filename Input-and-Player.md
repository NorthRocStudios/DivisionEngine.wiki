Input is a static polling API filled by the host: Avalonia forwards keyboard and pointer events in the editor, Silk.NET forwards them in the player. Gameplay code reads key and mouse state; it does not subscribe to events.

## InputSystem

`DivisionEngine.Input.InputSystem` is a singleton (`InputSystem.Instance`) created by each host.

| Member | Meaning |
| --- | --- |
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
| `AccumulateMouseUVDelta(float2)` | Used by the editor for captured relative look |
| `InvokeInputUpdate()` | Clears per-frame deltas |

`KeyCode` covers letters, digits, function keys, modifiers, editing keys, arrows, punctuation, numpad and a few system keys. `MouseCode` covers left/middle/right, buttons 4–12 and `Unknown`.

Deltas are cleared by `InputSystemUpdateSystem`: in `EditorUpdate` outside play mode, and in `FixedUpdate` while in play mode. Read input from `Update` or later; reading before the update system runs gives the previous frame's deltas.

```csharp
using DivisionEngine.Input;

if (InputSystem.IsPressed(KeyCode.E) && !InputSystem.IsCtrlPressed())
{
    // interact
}

float2 mouse = InputSystem.MouseUV;
```

## Editor camera

The editor's free camera is an entity with `Transform`, `Camera` and `EditorCamera`. `EditorCameraSystem` enables it outside play mode and disables gameplay cameras, then reverses that during play.

| Input | Action |
| --- | --- |
| `W`/`A`/`S`/`D`, arrows | Move |
| `Q`/`E`, Page Down/Page Up | Move down/up |
| `Shift` | Sprint (`sprintMultiplier`) |
| Right mouse drag | Look; sensitivity is `EditorCamera.mouseSensitivity × EngineSettings.MouseSensitivity` |
| Mouse wheel | Scale `movementSpeed` by 5% per notch |

Pointer input for the embedded viewport is routed by `DivisionRenderView`; the cursor is re-centered during right-drag look on Windows.

## Player controls

The `Player` component marks a camera as locally controlled. `PlayerSystem` reads the same keys as the editor camera and writes the entity's `Transform`:

| Field | Default | Meaning |
| --- | --- | --- |
| `movementSpeed` | 4 | Units per second |
| `mouseSensitivity` | 2 | Multiplied by the engine setting |
| `sprintMultiplier` | 2 | Shift multiplier |

Vertical movement is `Q`/`E` or Page Down/Page Up. The wheel changes `movementSpeed` at runtime. Looking requires holding the right mouse button; yaw is applied around world up and pitch around the camera's local right axis, so the view never rolls.

The default world's camera has both `Camera` and `Player`, and `DefaultEntities.Camera` adds the same pair.

## Launching the player

`DivisionEngine.Player.exe` accepts:

```bash
DivisionEngine.Player.exe --project "C:\Projects\MyGame"
DivisionEngine.Player.exe -p "C:\Projects\MyGame"
DivisionEngine.Player.exe "C:\Projects\MyGame"
DivisionEngine.Player.exe "C:\Projects\MyGame\MyGame.divp"
```

A bare directory or a `.divp` path is accepted as the first argument. If the path is missing or the project fails to load, the player falls back to the default world. There is no windowed/headless switch: the player always opens a Silk.NET window.

The player enters play mode immediately: it calls `CallAppStart`, `EngineCore.EnterPlayMode`, starts the ECS loop on a background task, creates the renderer on the main thread and subscribes Silk.NET keyboard/mouse events. See [Engine Architecture](Engine-Architecture) for the loop details and the current script-hosting difference.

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

Use `TimeSystem.DeltaTimeF` for frame-rate-independent movement, and `InputSystem.MouseUVDelta` for look or dragging.

## Limits

- There is no gamepad, touch or gesture API; trackpad input arrives as ordinary pointer movement and scroll.
- Key bindings are fixed. The Settings window exposes mouse sensitivity only.
- Input is polled, not event-driven. Code that needs edge-triggered behavior should track state between frames.
- The editor consumes some keys for shortcuts (`Delete`, `Ctrl+D`, `Ctrl+Z`, `Ctrl+Y`, `Ctrl+S`); see [Editor Overview](Editor-Overview).
