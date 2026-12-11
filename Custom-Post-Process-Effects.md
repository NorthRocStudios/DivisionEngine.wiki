Custom post-process effects let a project add its own image effects without rebuilding
the engine. An effect is two ordinary script assets:

1. a DivisionCompute shader struct marked `[Shader]` and `[CustomPostProcess]`;
2. an ECS component marked `[CustomPostProcess(typeof(MyShader))]` that derives from
   `CustomPostProcessComponent` and holds the effect's settings.

Both compile through the normal project script pipeline. The editor reloads the
script assembly, the effect registry refreshes, and DivisionCompute translates and
compiles the shader at runtime. No engine rebuild and no editor restart is needed.

The engine's own post effects (DOF, FXAA, colour correction, lens distortion, bloom,
chromatic aberration, vignette) keep their existing settings. Custom effects run **after**
that built-in chain and can be reordered per camera. See
[Rendering Pipeline](Rendering-Pipeline) for where the stage sits in the frame and
[Cameras and Post Processing](Cameras-and-Post-Processing) for the built-in chain.

## Shader contract

```csharp
using DivisionEngine;
using DivisionEngine.Graphics;
using DivisionEngine.MathLib;
using DivisionEngine.Rendering;

[Shader]
[CustomPostProcess]
public struct LensDistortionShader
{
    public float width;
    public float height;
    public float aspect;
    public float intensity;

    [ShaderResource] public RWTexture2D<float4> inputTexture;
    [ShaderResource] public RWTexture2D<float4> outputTexture;

    [Kernel(8, 8, 1)]
    public void Execute(uint3 id)
    {
        int2 pixel = new int2((int)id.x, (int)id.y);
        if (pixel.x >= width || pixel.y >= height) return;
        // ... write outputTexture[pixel] from inputTexture ...
    }
}
```

Requirements:

- A `[Kernel]` method named `Execute`; it is the only kernel the stage dispatches.
  A shader without it is reported as a contract error.
- Required resources: `inputTexture` and a writable `outputTexture` (both
  `RWTexture2D<float4>`; `inputTexture` may also be a read-only `Texture2D<float4>`).
  `outputTexture` must be writable; a read-only declaration is a contract error.
- Optional resource: `depthNormals` (`Texture2D<float4>` or `RWTexture2D<float4>`).
- No other resources are bound. Put extra data in the component fields and shader
  uniforms rather than declaring extra textures or buffers.

The renderer fills these uniforms when the shader declares them:

| Uniform | Type | Value |
| --- | --- | --- |
| `width` | `float` | Frame width in pixels |
| `height` | `float` | Frame height in pixels |
| `aspect` | `float` | `width / height` |
| `time` | `float` | Seconds the renderer has elapsed |
| `deltaTime` | `float` | Current frame delta in seconds |
| `frameCount` | `int` | World frame counter |

Every other shader uniform is matched to an instance field with the same name on the
effect component (public or private; static, const and readonly fields are skipped).
Supported field types: `float`, `int`, `uint`, `bool`, `int`/`uint` enums, and the
DivisionMath `float2/3/4`, `int2/3/4`, `uint2/3/4` vectors. A shader uniform without a
matching component field logs a warning once and is not updated by the effect (it keeps
its last value). A component field with no matching uniform is ignored. The base class
fields `enabled` and `sortOrder` are reserved for the effect controller and are never
mapped, and the built-in uniform names above take precedence over component fields with
the same name.

## Component contract

```csharp
using DivisionEngine.Components.FieldAttributes;
using DivisionEngine.Components.SDFs.Effects;
using DivisionEngine.Rendering;

[CustomPostProcess(typeof(LensDistortionShader))]
public class LensDistortion : CustomPostProcessComponent
{
    [Range(-0.5f, 0.5f)] public float intensity = 0.25f;
}
```

`CustomPostProcessComponent` supplies:

- `enabled` — the effect is skipped (and its shader is not compiled) while false.
- `sortOrder` — chain position; lower runs first. The inspector manages this with
  up/down buttons, so it is hidden from the normal field list.
  `CustomPostProcessRegistry.CompareEffects` breaks ties with the attribute's `Order`
  and then the display name.
- `Clone()` — a `MemberwiseClone`-based copy, so new effects only declare their
  settings.

`CustomPostProcessAttribute` takes an optional `DisplayName`, `Description` and
`Order`, which the inspector uses for the card, tooltip and initial ordering.

The component is a normal ECS component on the camera entity. World save/load,
undo/redo, copy/paste and script hot reload already handle it.

## Adding an effect in the editor

Select the camera and open its **PostProcessing** card. The **Custom Post Process
Effects** section lists the effects on that camera; **Add Effect** shows every
registered effect component not already on the camera. Effect components are
deliberately hidden from the generic Add Component menu so all post-process settings
live in the PostProcessing card.

Each effect card has an Enabled toggle, up/down order buttons, the component's fields,
and a remove button. Adding, removing and reordering goes through the undo stack.

If a shader fails to compile or violates the contract, the card shows the error and
the effect is skipped without taking down the other post effects. Fixing the shader
and letting scripts recompile recovers the effect automatically. Registry-level
problems (a component whose shader was not found, or an abstract type) are listed at
the top of the section.

## Live reload

The effect registry refreshes whenever the script pipeline loads a new assembly. The
post-processing stage disposes its compiled custom shaders when the registry version
changes and compiles them again on the next frame. The registry keys effects and
shaders by full type name, so a component instance from an old script assembly keeps
working against the newly compiled shader even when `Reload World On Recompile` is
off.

## Custom component editors

Component scripts can replace the default reflection field list with a custom
inspector. Put the editor script in an `Editor` folder and give it the attribute:

```csharp
using Avalonia.Controls;
using DivisionEngine.Editor.Editing;

[CustomComponentEditor(typeof(MyComponent))]
public class MyComponentEditor : IComponentEditor
{
    public Control BuildEditor(ComponentEditorContext context)
    {
        StackPanel panel = new();
        panel.Children.Add(context.BuildFieldGroups(context.GetEditableFields()));

        panel.Children.Add(context.BuildCard(
            "Advanced",
            Material.Icons.MaterialIconKind.Cog,
            new TextBlock { Text = "Any Avalonia controls go here." },
            cardKey: $"MyComponent_Advanced_{context.EntityId}"));

        return panel;
    }
}
```

`ComponentEditorContext` exposes the component and entity, the default field editor,
foldout-aware field groups, collapsible cards with the editor's styling and saved expand
state, undo-aware field writes, and component add/remove helpers. `BuildFieldGroups` honours
`[Foldout]`/`[EndFoldout]`, so a component script's editor can present the same condensed
groups as the default inspector. The editor registry refreshes with the script pipeline, so
inspector scripts hot reload too.

## Limits

- One pass per effect. Multi-pass effects need to declare the extra render targets,
  which the current contract intentionally does not expose.
- Only the camera that owns the `PostProcessing` component renders its custom effects.
- Custom effects do not run in debug visualization modes, and they run after every
  built-in effect, so they cannot be interleaved with the built-in chain.
- Effect shaders cannot currently declare matrices as uniforms.

## Verification

`--cli custompost` is the end-to-end test. It creates a throwaway project with a
lens-distortion shader/component and a second vignette effect, renders before/after
frames, checks that disabling leaves the frame untouched, verifies that swapping the
chain order changes the result, hot-reloads the shader, and checks contract-error
isolation and recovery. PNGs are written under `artifacts/custom-post/`; the command
exits 1 on failure.

```bash
DivisionEngine.Editor.exe --cli custompost --width 640 --height 360
```

## See also

- [Rendering Pipeline](Rendering-Pipeline)
- [Rendering API](Rendering-API)
- [Cameras and Post Processing](Cameras-and-Post-Processing)
- [DivisionMath and DivisionCompute](DivisionMath-and-DivisionCompute)
- [Division CLI](Division-CLI)
