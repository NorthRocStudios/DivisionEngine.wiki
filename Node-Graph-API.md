The node graph is an editor-independent model in `DivisionEngine.Nodes`. Nodes declare typed ports, evaluate lazily when an output is pulled, and serialize to JSON. The editor's node windows are views over that model; the same graph can be evaluated headlessly.

## Model types

| Type | Role |
| --- | --- |
| `Node` | Abstract base; ports, id, name, position, graph, `Evaluate` |
| `NodePort` | Input or output port with a `NodeDataType`, default value, range, step and tooltip |
| `NodeConnection` | One output-to-input link |
| `NodeGraph` | Nodes, connections, validation, evaluation and change events |
| `NodeGraphEvaluationResult` | Evaluated node count, errors and duration |
| `NodeDataType` / `NodeValueKind` | Type descriptor used for connection compatibility |
| `NodeEvaluationContext` | The inputs resolved for one node evaluation |
| `NodeValueCoercion` | Converts an upstream value into the receiving port's type |
| `NodeTypeRegistry` / `NodeTypeRegistration` | Menu registration, type-id lookup and instance creation |
| `NodeReflection` / `NodePropertyDescriptor` | Reflected `[NodeProperty]` access used by the inspector and serializer |
| `NodeGraphSerializer` | JSON round-trip and clone |
| `NodeMenuItemAttribute` / `NodePropertyAttribute` / `NodeCatalogHiddenAttribute` | Declarative registration and inspection metadata |

`NodeValueKind` covers `Any`, `Float`, `Numeric`, `Int`, `Bool`, `String`, `Vector2`, `Vector3`, `Vector4`, `Color`, `Texture`, `Audio`, `Sdf`, `Material` and `Object`. `Numeric` is the polymorphic kind used by the math nodes: a float or vector whose concrete type is resolved from the connected inputs. `NodeDataType` also carries an optional CLR type, which is how `Color` and `Vector4` stay distinct even though both are a `float4`.

## Typed ports

`NodeDataType.IsCompatibleWith` decides whether an output may feed an input:

| Output → input | Allowed |
| --- | --- |
| `Any` on either side | Always |
| Same kind | Yes (`Object` also requires the CLR types to be assignable) |
| `Numeric` → any of `Float`, `Int`, `Vector2`, `Vector3`, `Vector4` (and the reverse) | Yes; the receiving port's concrete type wins |
| `Int` → `Float` | Yes |
| `Vector3` / `Vector4` → `Color`, `Color` → `Vector3` / `Vector4` | Yes |
| Anything else | No; the error names both port types, for example `Color cannot connect to Float.` |

Values are converted on the way in by `NodeValueCoercion.Coerce`, so a concrete port receives the type it declares while polymorphic and untyped ports receive the value unchanged:

| Receiving port | Conversion |
| --- | --- |
| `Float` | `int` and any vector contribute their first component |
| `Int` | Truncated from the numeric value |
| `Bool` | Non-zero is true |
| `Vector2` / `Vector3` / `Vector4` | Scalars broadcast to every component, short vectors are padded with zeros, long vectors are truncated |
| `Any`, `Numeric`, `Sdf`, `Audio`, `Material`, `Texture`, `Object` | Passed through unchanged |

An input port created with `allowMultipleConnections: true` accepts many upstream links and resolves all of them; `context.GetInputs(name)` returns them in connection order. Every other input holds at most one link, and connecting a second output replaces the first. The built-in users of a multi-connection port are the variable-arity geometry operators (`Union List`, `Smooth Union List`), which expose a single `Shapes` port.

## Writing a node

```csharp
using DivisionEngine.Nodes;

[NodeMenuItem("Math/Clamp", Description = "Clamps a float to a range.")]
public sealed class ClampNode : Node
{
    [NodeProperty(Min = -100, Max = 100, Step = 0.01)] public float min;
    [NodeProperty(Min = -100, Max = 100, Step = 0.01)] public float max = 1f;

    private readonly NodePort result;

    public ClampNode()
    {
        AddInput<float>("Value", 0f, min: -100, max: 100, step: 0.01, tooltip: "Value to clamp.");
        result = AddOutput<float>("Result", "The clamped value.");
    }

    public override object? Evaluate(NodeEvaluationContext context, NodePort? output)
    {
        // Evaluate is called once per requested output port.
        if (output != result) return null;
        return System.Math.Clamp(context.GetInput<float>("Value"), min, max);
    }
}
```

The port API has three input shapes and two output shapes:

| Member | Use |
| --- | --- |
| `AddInput<T>(name, defaultValue, allowMultipleConnections, min, max, step, tooltip)` | Typed port inferred from `T` |
| `AddInput(name, NodeDataType)` | Explicit kind with no default value |
| `AddInput(name, NodeDataType, defaultValue, ...)` | Explicit kind and default; required when one CLR type maps to two kinds (`Color` and `Vector4` are both `float4`) |
| `AddOutput<T>(name, tooltip)` / `AddOutput(name, NodeDataType, tooltip)` | Outputs; outputs never carry a default |

- Ports get a stable id from the direction and name (`in.Value`, `out.Result`); a duplicate name gets a numeric suffix (`in.Value2`). The *name* is the key used by `context.GetInput`, by serialization and by `Node.FindPort`, which is case-insensitive.
- `Evaluate` is called once per requested output port. Return `null` for outputs you do not produce; a node with no outputs is evaluated once with a `null` port. Use `ResolveOutputDataType` to make an output's concrete type depend on its inputs, as the numeric math nodes do.
- `NodeEvaluationContext` exposes `Node`, `Graph`, `IsConnected(portName)`, `GetInput(portName)`, `GetInputs(portName)` and `GetInput<T>(portName)`; the typed getter converts numeric primitives and falls back to `default` or to an explicit fallback value.
- Call `NotifyChanged()` when node data changes outside the editor's setters; it raises `Node.Changed` and the owning graph's `NodeChanged`. Edits made through `SetPortDefault` and `SetNodeProperty` already do this and also invalidate previews and thumbnails.
- `[NodeProperty]` exposes a public field or property in the inspector and serializes it with the graph. It supports `DisplayName`, `Min`, `Max`, `Step`, `Tooltip` and `HideInInspector`. Add `[Color]` (from `DivisionEngine.Components.FieldAttributes`) to a `float4` member to get the colour picker instead of four numbers.
- `[NodeMenuItem]` registers the class in the add-node catalog; the menu path uses slashes for categories. `[NodeCatalogHidden]` keeps a type registered for loading but out of every menu.

## Graph API

| Member | Behavior |
| --- | --- |
| `AddNode(Node)` | Attaches a node; throws if it already belongs to a graph or its id is duplicated |
| `RemoveNode(Node)` / `RemoveNode(string id)` | Removes the node and every connection touching it |
| `FindNode(string id)` | Lookup by stable id |
| `CanConnect(output, input, out reason)` | Direction, ownership, self-link, type and cycle checks |
| `TryConnect(output, input, out connection, out error)` | Validates and creates a connection, replacing the existing link of a single-connection input |
| `RemoveConnection(NodeConnection)` / `DisconnectInput(NodePort)` | Remove links |
| `GetInputConnection` / `GetInputConnections` / `GetOutputConnections` / `GetConnections(port)` / `IsInputConnected` / `IsOutputConnected` | Inspect wiring |
| `GetTopologicalOrder(out cyclicNodes)` | Evaluation order plus the nodes that could not be ordered |
| `EvaluateAll()` | Evaluates every node, returning errors and duration |
| `TryEvaluateNode` / `TryEvaluateOutput` / `TryEvaluateInput` | Evaluate one target and report failure |
| `NotifyNodeChanged(Node)` / `NotifyGraphReloaded()` | Raise the corresponding change event |

Connection rules enforced by the graph:

- Output → input only, and both ports must belong to the same graph.
- The `NodeValueKind` pair must be compatible, using the rules above.
- A node cannot connect to itself.
- A connection that would create a cycle is rejected.
- A single-connection input replaces its existing link; multi-connection ports accumulate them.

Evaluation pulls values on demand and caches one value per node and output for the duration of a run. Unconnected inputs resolve to their port default (coerced to the port type), and every connected value is coerced before the node sees it. Exceptions thrown by a node become error strings instead of aborting the run, and a cycle reached during evaluation is reported the same way.

Graph changes raise `Changed` with `NodeGraphChangeKind` (`NodeAdded`, `NodeRemoved`, `ConnectionAdded`, `ConnectionRemoved`, `NodeChanged`, `GraphReloaded`), and `Node.Changed` fires alongside it for the node whose data changed. A host can subscribe at either level; the editor windows instead update their wrappers from the view-model operation that made the change and raise their own `GraphStructureChanged`/`NodeValueChanged` events, which the preview and inspector subscribe to.

## Registration

`NodeTypeRegistry` is the single source of truth for node types:

```csharp
NodeTypeRegistry.Register<ClampNode>("Math/Clamp", description: "Clamps a float", icon: "ArrowCollapseHorizontal");
NodeTypeRegistry.Register(typeof(ClampNode), "Math/Clamp");

NodeTypeRegistration? registration = NodeTypeRegistry.GetRegistration(typeof(ClampNode));
Node? node = registration?.CreateInstance();
bool created = NodeTypeRegistry.TryCreate(typeId, out Node? instance, out string? error);
```

`EnsureAssembly(assembly)` scans an assembly for `[NodeMenuItem]` classes (and for geometry nodes declaring `[DsdfOperator]`) exactly once; the static constructor scans `DivisionEngine.Core`, and the node editor scans its own assembly. Registration requires a concrete `Node` with a public parameterless constructor. The `typeId` is the node's `Type.FullName`, which is also what serialization stores. Registering the same type twice is a no-op; two different types with the same full name throw. `NodeTypeRegistration` exposes `MenuPath`, `DisplayName`, `Category`, `Description`, `Icon` and `Hidden`, and the catalog UI is built from `NodeTypeRegistry.All`.

## Serialization

`NodeGraphSerializer.Serialize` writes a versioned JSON document containing nodes (id, type id, name, position, input port defaults, `[NodeProperty]` values) and connections (output node and port to input node and port). `Deserialize` recreates nodes through the registry, collects every problem it finds — unknown type, unknown port, unknown property, incompatible connection — and throws `NodeGraphSerializationException` with one entry per problem in `Details`. `Clone` is serialize + deserialize. `float2`/`float3`/`float4` values are written as JSON arrays; the readers also accept objects with `x`/`y`/`z`/`w` or `r`/`g`/`b`/`a` keys.

The editor saves graphs as `*.nodegraph.json` and also accepts `*.json` when opening.

## Editor view models

`DivisionEngine.Editor.ViewModels.NodeEditorWindowViewModel` is the reusable window model:

- The constructor is protected; derive a view model per tool and pass a graph name and icon.
- `Graph` is the model; `Nodes`, `Connections`, `SelectedNodes` and `SelectedConnection` are the observable wrappers. `GraphName` writes through to the model name, and `WindowSubtitle` and `GraphSummary` are derived node and connection counts.
- Seeding: the protected `SetGraphModel(graph, markDirty, resetHistory)` replaces the graph and rebuilds every wrapper; `AddNode(NodeTypeRegistration, x, y)` or `AddNode(typeId, x, y)` adds one; `ConnectPorts(a, b)` wires two port wrappers in either order.
- Override `CreateNodeViewModel(Node)` to supply custom node visuals, and `IsNodeTypeVisible(NodeTypeRegistration)` to scope the add-node catalog.
- `SerializeGraph()`, `LoadGraph(json)` and `MarkSaved()` wrap the serializer and the dirty flag.
- The view model owns a 100-state undo/redo history (`Undo`, `Redo`, `ClearHistory`, `BeginChange`/`EndChange`, `RecordChange`), with rapid same-label commits coalesced within 800 ms. Each step is a serialized graph snapshot, so every edit recorded through those methods can be undone.
- Selection, framing (`FrameAll`, `FrameSelection`, `ResetView`, `RequestFrameAfterLayout`), zoom/pan (`ZoomAt`, `WorldToScreen`, `ScreenToWorld`), the add-node search (`OpenNodeSearch`, `SearchGroups`, `AddFirstSearchResult`) and the status and evaluation state (`StatusText`, `EvaluationSummary`, `HasEvaluationError`) live here too.
- `EvaluateGraph()` runs `EvaluateAll` and returns the result.

A window with a document format or a preview pane adds to that surface: override `HasDocumentTransfer`, the document labels and `ImportDocument`/`ExportDocument` for a file format, and `OnViewAttached`, `OnPreviewSizeChanged`, `OnPreviewPointerWheel`, `OnPreviewPointerDrag` and `OnPreviewReset` for a preview. `ShowPreviewPane`, `PreviewTitle`, `PreviewStatus` and `UpdatePreview` drive the preview pane that sits above the inspector.

The window catalog and the `App.axaml` data templates are compiled into the editor, so adding a new node-editor window is an editor source change, not a runtime plugin registration. Node types can come from any assembly scanned with `NodeTypeRegistry.EnsureAssembly`; nothing in the editor scans project scripts for node types today.

## Built-in nodes

| Category | Nodes | Listed in |
| --- | --- | --- |
| `Input` | Float, Vector 3, Vector 4, Color | Every node window |
| `Math` | Add, Subtract, Multiply, Divide, Modulo, Round, Lerp, Inverse Lerp, Split Vector 3, Quaternion to Euler, Euler to Quaternion | Every node window |
| `Math/Trig` | Sin, Cos, Tangent, Asin, Acos, Atan | Every node window |
| `Geometry/Primitives` | Sphere, Box (with optional rounding), Torus, Cylinder, Capsule, Cone, Plane, Ellipsoid, Pyramid, Hex Prism, Link | Geometry Editor |
| `Geometry/Transforms` | Translate, Rotate, Scale, Mirror | Geometry Editor |
| `Geometry/Combine` | Boolean (union/subtract/intersect), Smooth Union, Smooth Subtract, Smooth Intersect, Union List, Smooth Union List | Geometry Editor |
| `Geometry/Modifiers` | Round, Shell, Displace Noise, Twist, Elongate | Geometry Editor |
| `Geometry/Repetition` | Repeat Cartesian, Repeat Radial | Geometry Editor |
| `Geometry/Fractals` | Mandelbulb, Menger Sponge, Mandelbox | Geometry Editor |
| `Geometry/Material` | Set Material | Geometry Editor |
| `Geometry/Parameters` | Control | Geometry Editor |
| `Output` | Geometry Output | Geometry Editor |

The numeric math and trig nodes are polymorphic: their ports accept a float, `float2`, `float3` or `float4`, scalar inputs broadcast across the components, the result follows the widest connected input, and the output port reports the resolved type. Divide and Modulo return 0 for a zero divisor component, and Round uses nearest-integer rounding.

The geometry operators produce a CPU-side `SdfShape` — a sampler of distance, material index and preview colour — which is the value carried by the `Sdf` value kind. That shape tree is what the Geometry Editor previews and what `DsdfGraphConverter.Export` (see [Geometry Editor](Geometry-Editor)) bakes into a `.dsdf` document; the graph itself does not feed the renderer's SDF scene, which is built from ECS components in `SDFRenderSystem`.

Superseded types stay registered for old files but are hidden from every catalog: the legacy merged `Math` node (`Math/Math`), the separate `Box`, `Subtract` and `Intersect` geometry nodes, and the retired SDF primitive, SDF preview and audio nodes that the current library replaced.

## Headless checks

```bash
DivisionEngine.Editor.exe --cli nodetest
DivisionEngine.Editor.exe --cli geometrytest
```

`nodetest` exercises registry discovery, typed connections, numeric and trig evaluation (float and vector), port defaults and clamping, cycle rejection, coercion, rotation conversion nodes and serialization round-trips including properties and `Clone`. `geometrytest` covers the DSDF operator table, the requirement that every operator has an editor node, and graph import/export round-trips. Both exit non-zero on failure, so they can run in CI after node changes.

## Limits

- The graph is CPU-evaluated; there is no GPU node evaluation or shader-graph backend.
- A graph result is not a scene object. Only the Geometry Editor's `.dsdf` export is portable, and no render system consumes that document yet.
- Node types are identified by `Type.FullName`; renaming a node class breaks existing saved graphs unless the old type is kept or the JSON is migrated.
- The editor cannot open a generic node window without a derived view model and catalog support.
- Custom node UI is code: subclass `NodeViewModel`, override `ContentHeight`/`DrawContent`, and return it from `CreateNodeViewModel`. There is no per-node data template mechanism.

See [Node Editor](Node-Editor) for the user-facing windows and controls, and [Geometry Editor](Geometry-Editor) for the geometry node library and DSDF integration.
