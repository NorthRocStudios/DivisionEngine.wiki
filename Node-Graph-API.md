The node graph is an editor-independent model in `DivisionEngine.Nodes`. Nodes declare typed ports, evaluate lazily when an output is pulled, and serialize to JSON. The editor's Node Editor window is a view over that model; the same graph can be evaluated headlessly.

## Model types

| Type | Role |
| --- | --- |
| `Node` | Abstract base; ports, position, name, graph, `Evaluate` |
| `NodePort` | Input or output port with a `NodeDataType`, default value, range and tooltip |
| `NodeConnection` | One output-to-input link |
| `NodeGraph` | Nodes, connections, validation, evaluation and change events |
| `NodeDataType` / `NodeValueKind` | Type descriptor used for connection compatibility |
| `NodeTypeRegistry` | Menu registration and type-id lookup |
| `NodeGraphSerializer` | JSON round-trip and clone |
| `NodeGraphEvaluationResult` | Evaluated node count, errors and duration |

`NodeValueKind` covers `Any`, `Float`, `Int`, `Bool`, `String`, `Vector2/3/4`, `Color`, `Texture`, `Audio`, `Material`, `Object` and `Sdf`.

## Writing a node

```csharp
using DivisionEngine.MathLib;
using DivisionEngine.Nodes;

[NodeMenuItem("Math/Clamp", Description = "Clamps a float to a range")]
public class ClampNode : Node
{
    [NodeProperty(Min = -100, Max = 100)] public float min;
    [NodeProperty(Min = -100, Max = 100)] public float max = 1f;

    private readonly NodePort result;

    public ClampNode()
    {
        AddInput<float>("Value", 0f);
        result = AddOutput<float>("Result");
    }

    public override object? Evaluate(NodeEvaluationContext context, NodePort? output)
    {
        if (output != result) return null;
        return math.clamp(context.GetInput<float>("Value"), min, max);
    }
}
```

- `AddInput<T>` and `AddOutput<T>` create ports with a stable ID (`in.Value`, `out.Result`). Input defaults make every port usable without a connection.
- `Evaluate` is called once per requested **output port**. Return `null` for outputs you do not produce or for sink nodes.
- `context.GetInput<T>(portName)` returns the connected value or the port default, converting numeric primitives. `GetInputs` returns all values for a multi-connection input; `IsConnected` tests whether a connection exists.
- Call `NotifyChanged()` when a property changes so previews invalidate.
- `[NodeProperty]` exposes a field in the editor inspector and includes it in serialization. `[NodeMenuItem]` registers the class in the add-node menu; the menu path uses slashes for categories.

## Graph API

| Member | Behavior |
| --- | --- |
| `AddNode(Node)` | Attaches a node; throws if it already has a graph or the ID is duplicated |
| `RemoveNode(Node)` / `RemoveNode(string id)` | Removes the node and every connection touching it |
| `FindNode(string id)` | Lookup by stable ID |
| `CanConnect(output, input, out reason)` | Type, direction, self-link and cycle checks |
| `TryConnect(output, input, out connection, out error)` | Validates and creates a connection |
| `RemoveConnection(NodeConnection)` / `DisconnectInput(NodePort)` | Remove links |
| `GetInputConnection(s)` / `GetOutputConnections` / `IsInputConnected` | Inspect wiring |
| `GetTopologicalOrder(out cyclicNodes)` | Evaluation order plus any cyclic nodes |
| `EvaluateAll()` | Evaluates every node, returning errors and duration |
| `TryEvaluateNode`, `TryEvaluateOutput`, `TryEvaluateInput` | Evaluate one target and report failure |

Connection rules enforced by the graph:

- Output → input only; direction and `NodeDataType` must be compatible.
- A node cannot connect to itself.
- A connection that would create a cycle is rejected.
- Single-connection inputs replace the existing link; ports can opt into multiple connections.

Graph changes raise `Changed` with `NodeGraphChangeKind` (`NodeAdded`, `NodeRemoved`, `ConnectionAdded`, `ConnectionRemoved`, `NodeChanged`, `GraphReloaded`). The editor uses these events for undo, previews and dirty state.

## Registration

`NodeTypeRegistry` is the single source of truth for node types:

```csharp
NodeTypeRegistry.Register<ClampNode>("Math/Clamp", description: "Clamps a float", icon: "ArrowCollapseHorizontal");
NodeTypeRegistry.Register(typeof(ClampNode), "Math/Clamp");

NodeTypeRegistration? registration = NodeTypeRegistry.GetRegistration(typeof(ClampNode));
Node? node = registration?.CreateInstance();
bool created = NodeTypeRegistry.TryCreate(typeId, out Node? instance, out string? error);
```

`EnsureAssembly(assembly)` scans an assembly for `[NodeMenuItem]` classes. Registration requires a concrete `Node` with a public parameterless constructor; duplicate full names throw. `typeId` is the node's `Type.FullName`, which is also what serialization stores. Use either `[NodeMenuItem]` or an explicit `Register` call for a type, not both.

## Serialization

`NodeGraphSerializer.Serialize` writes a versioned JSON document containing nodes (type id, name, position, input defaults, `[NodeProperty]` values) and connections. `Deserialize` recreates nodes through the registry and throws `NodeGraphSerializationException` with details when a type is unknown or a value cannot be parsed. `Clone` is serialize + deserialize.

The editor saves graphs as `*.nodegraph.json`.

## Editor view models

`DivisionEngine.Editor.ViewModels.NodeEditorWindowViewModel` is the reusable window model:

- The constructor is protected; derive a view model per tool and pass a graph name and icon.
- `Graph` is the model; `Nodes` and `Connections` are observable wrappers.
- Override `CreateNodeViewModel(Node)` to supply custom node visuals; the default is `NodeViewModel`.
- Call `SetGraphModel(graph)` after seeding a graph, or use `AddNode(typeId, x, y)` and `ConnectPorts` on the view model.
- `SerializeGraph()` and `LoadGraph(json)` wrap the serializer.
- The view model owns its own 100-state undo history (`Undo`, `Redo`, `ClearHistory`), selection, zoom/pan, node search, framing, duplication and deletion.
- `EvaluateGraph()` runs the model and exposes `EvaluationSummary` and `HasEvaluationError`.

The window catalog and `App.axaml` data templates are compiled into the editor, so adding a new node-editor window is an editor source change, not a runtime plugin registration. Node **types** can come from script assemblies that are loaded by the editor.

## Built-in nodes

| Category | Nodes |
| --- | --- |
| Input | Float, Vector 3, Color |
| Math | Add, Subtract, Multiply, Split Vector 3 |
| SDF | Sphere, Box, Union |
| Output | SDF Preview |
| Audio | Sine Wave |

The SDF nodes produce a CPU-side `SdfShape` (`Func<float3, float>` plus a color) and the SDF Preview node ray-marches it in the editor. That graph is a sandbox for node evaluation and preview; it does **not** feed the renderer's SDF scene, which is built from components. Graph SDF evaluation uses `System.MathF`, not DivisionMath.

## Headless checks

`DivisionEngine.Editor.exe --cli nodetest` exercises the registry, typed connections, evaluation, cycle rejection and serialization without opening the editor. It exits non-zero on failure, so it can run in CI after node changes.

## Limits

- The graph is CPU-evaluated; there is no GPU node evaluation or shader-graph backend.
- SDF node results are preview-only and disconnected from scene rendering.
- Node types are identified by `Type.FullName`; renaming a node class breaks existing saved graphs unless the old type is kept or the JSON is migrated.
- The editor cannot open a generic node window without a derived view model and catalog support.
- There is no custom node UI beyond the default view model unless you subclass `NodeViewModel` and provide the data template in editor code.

See [Node Editor](Node-Editor) for the user-facing window and controls.
