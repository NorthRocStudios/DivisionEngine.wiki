`DivisionEngine.MathUtilities.Curve` is a keyed animation curve: an ordered set of `CurveKey` values, cubic interpolation between them, and optional wrapping outside the keyed range. It has no scene dependency, so any component or script can expose one. `PostProcessing` uses the same type for colour correction.

## Exposing a curve to the inspector

Declare a public `Curve` field on a component. The Properties window recognizes the type and draws a compact curve thumbnail in the field row; clicking the thumbnail opens the larger curve editor in a popup, in the same way a colour field opens the colour picker.

```csharp
using DivisionEngine;
using DivisionEngine.MathUtilities;

public class MyComponent : IComponent
{
    public Curve curve = Curve.EaseInOut(0f, 0f, 1f, 1f);

    public IComponent Clone() => new MyComponent
    {
        curve = curve.Clone(),
    };
}
```

`Curve` is a mutable reference type. Clone it in your component's `Clone` so duplicated entities and undo snapshots do not share one instance. `new Curve()` is empty; `Curve.Linear`, `Curve.EaseInOut` and `Curve.Constant` create conventional two-key starting shapes.

## Sampling

```csharp
float value = curve.Evaluate(t);
```

`Evaluate` returns 0 for an empty curve or a NaN time, the single key's value for a one-key curve, and the first/last value for infinite times. Outside the keyed range it applies `PreWrapMode` and `PostWrapMode`:

| Mode | Behavior outside the keyed range |
| --- | --- |
| `Clamp` (default) | Holds the nearest endpoint value |
| `Loop` | Repeats the curve |
| `PingPong` | Repeats the curve, reversing every other pass |
| `Once`, `Default`, `ClampForever` | Also hold the nearest endpoint when sampling a standalone curve; the distinction matters to clip playback |

`PreWrapMode` and `PostWrapMode` can be set independently, so a curve can clamp before its first key and loop after its last.

## Keys and interpolation

| `CurveKey` member | Meaning |
| --- | --- |
| `time`, `value` | Position of the key and the value the curve reaches there |
| `inTangent`, `outTangent` | Slope entering and leaving the key |
| `inWeight`, `outWeight` | Bezier control-point weights for a weighted key |
| `weightedMode` | Which weights are active: `None`, `In`, `Out` or `Both` |

Keys are ordered by time. `AddKey` replaces a key whose time is within `1e-6` of the requested time. With no weighted tangent on either side of a segment the curve is a cubic Hermite spline. If either side is weighted, that segment becomes a cubic Bezier; the default weight (`CurveKey.DefaultWeight`, one third) places the control points where the Hermite curve would have them.

| Member | Signature | Notes |
| --- | --- | --- |
| `Length` | `int Length { get; }` | Number of keys |
| `Keys` | `CurveKey[] Keys { get; }` | Returns a copy; the array is ordered by time |
| Indexer | `CurveKey this[int index] { get; set; }` | Assigning a key re-sorts the curve |
| `AddKey` | `int AddKey(float time, float value)` / `int AddKey(CurveKey key)` | Returns the ordered key index; replaces a key at the same time |
| `MoveKey` | `int MoveKey(int index, CurveKey key)` | Removes the old key and re-inserts the supplied key; returns its new index |
| `RemoveKey` / `ClearKeys` / `SetKeys` | `void RemoveKey(int index)` / `void ClearKeys()` / `void SetKeys(IEnumerable<CurveKey>)` | |
| `SmoothTangents` | `void SmoothTangents(int index, float weight)` | `0` makes the tangents flat; `1` uses the full neighbouring slope; a local minimum or maximum is flattened |
| `Clone` | `Curve Clone()` | Deep copy of the keys and wrap modes |
| `Evaluate` | `float Evaluate(float time)` | Samples the curve |
| Factories | `Curve.Linear(...)` / `Curve.EaseInOut(...)` / `Curve.Constant(...)` | Two-key starting shapes |
| Text | `Curve.Parse(string?)` / `Curve.TryParse(string?, out Curve?)` / `ToString()` | Round-trips the compact serialized form |

## Editing from code

```csharp
int index = curve.AddKey(time, value);   // keeps keys ordered
index = curve.MoveKey(index, new CurveKey(newTime, newValue));
curve.RemoveKey(index);
curve.SmoothTangents(index, 1f);         // 0 = flat tangents, 1 = full neighbouring slope
```

`MoveKey` re-sorts the list and returns the key's new index, so update the index you keep after moving a key. `SmoothTangents` clamps its weight to 0..1.

## Post-processing colour curves

`PostProcessing` uses the same `Curve` type for colour correction: `toneCurve` shapes the master response, and `redCurve`, `greenCurve` and `blueCurve` refine each channel after it. All four default to `Curve.Linear(0, 0, 1, 1)`, so the effect is a no-op until a curve changes. `colorCurveStrength` blends the curved result back toward the HSL-graded colour.

The renderer bakes the four curves into a 256x1 RGBA LUT on the CPU, composing the master curve into each channel, then samples it once per channel in `HSLShader`. The inspector shows a thumbnail for each curve; clicking one opens the same editor described below.

## Serialization

`Serialize` and `Deserialize` understand `Curve` fields, so a curve survives project saves without any extra markup:

```text
(Curve:Clamp:Clamp:0,0,0,0,0.333333343,0.333333343,None;1,1,0,0,0.333333343,0.333333343,None)
```

The format is `(Curve:PreWrap:PostWrap:key;key;...)`, and each key is `time,value,inTangent,outTangent,inWeight,outWeight,weightedMode`. `Curve.Parse` and `Curve.TryParse` read the same format; a malformed value falls back to an empty curve. Formatting and parsing are invariant-culture.

The CLI test `DivisionEngine.Editor.exe --cli curvetest` covers evaluation, weights, wrap modes, editing, clone behavior and the save round trip. Add `--ui --out <file>` to render the inspector field offscreen.

## Inspector controls

- Click the compact curve thumbnail to open the larger popup editor.
- Drag a key to move it; drag the in/out tangent handles to change the slope.
- Double-click the graph to insert a key on the existing curve, preserving the current shape at that time.
- Right-click the graph for add/delete/smooth/flat-tangent/frame commands.
- Right-click the field row to reset to the component's default curve.
- Mouse wheel zooms time; Shift + wheel zooms values; middle-drag or drag empty graph space to pan.
- Delete (or Backspace) removes the selected key, `F` frames all keys, and Escape deselects.
- The toolbar adds a key at the view center, smooths tangents, frames all keys, opens the preset menu, and closes the popup with its X button.
- The Linear and Ease In-Out presets span the current key time range with values from 0 to 1, so they produce the expected shape even when keys already exist. Constant holds the first value.
- The Before/After pickers set the pre- and post-wrap modes.
- The popup closes with its X button, by clicking outside it, or by changing the selection.

See [Components API](Components-API) for the field and serialization rules and [Cameras and Post-Processing](Cameras-and-Post-Processing) for the post-process stack.
