The node editor is a reusable graph window for building tools: geometry, materials, procedural audio, or anything else expressible as typed nodes and links. It supports typed ports, drag-to-connect wiring, pan/zoom, node search, an inspector, undo/redo, live evaluation and JSON serialization.

## Opening it

Open **View → Examples → SDF Playground (Example)**. The View menu lists every editor window, and the **+** button on a tab group lists only the windows allowed in that panel's zone.

The SDF Playground is a demonstrator: its SDF nodes evaluate on the CPU and draw a ray-marched preview inside the node editor. It is independent of the scene renderer, which builds its SDFs from components.

## Canvas controls

| Input | Action |
| --- | --- |
| Drag empty space | Pan |
| Mouse wheel | Zoom around the cursor |
| Drag a node | Move it |
| Drag from output to input | Connect, with type checking |
| Drag a connection to empty space | Disconnect |
| Double-click a node | Edit inline values / open inspector |
| `Space` | Add-node search at the cursor |
| Right-click empty space | Add-node menu, duplicate, delete, frame selection |
| Right-click a node | Node actions, duplicate, delete, select source/target |
| `Delete` / `Backspace` | Delete selection |
| `Ctrl+A` | Select all |
| `Ctrl+D` | Duplicate selection |
| `Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z` | Undo / redo |
| `F` / `Home` | Frame selection / frame all |
| `Ctrl+S` / `Ctrl+O` | Save / open graph |
| `Esc` | Close search, cancel drag, or clear selection |

The toolbar provides open/save, undo/redo, Add Node, frame, zoom, **Evaluate**, and an inspector toggle. The status bar reports selection counts, zoom, evaluation errors and dirty state.

## Inspector and evaluation

Selecting a node shows its `[NodeProperty]` fields in the inspector, with ranges and steps. Inputs that are not connected use their port defaults, so a node can be configured entirely from the graph.

**Evaluate** runs a topological evaluation and reports the number of nodes, duration and any errors. Invalid connections are rejected with a message ("A node cannot connect to itself", "That connection would create a cycle", type mismatch), and cyclic graphs are reported rather than evaluated.

## Files

Graphs serialize to `*.nodegraph.json` through `NodeGraphSerializer`. The format stores node type IDs (`Type.FullName`), positions, input defaults, `[NodeProperty]` values and connections. Unknown node types fail to load with a detailed error.

## Extending the editor

- Derive from `NodeEditorWindowViewModel`, pass a graph name and icon, and override `CreateNodeViewModel(Node)` for custom node visuals.
- Seed a `NodeGraph` with nodes and call the protected `SetGraphModel(graph)`, or use `AddNode(typeId, x, y)` and `ConnectPorts`.
- Register node classes with `[NodeMenuItem("Category/Name", Description = "...", Icon = "...")]` and expose parameters with `[NodeProperty]`.
- Use `NodeTypeRegistry` for manual registration or lookup.
- The window catalog and `App.axaml` data templates are compiled into the editor, so adding a new node-editor window is an editor source change; node **types** can come from project scripts.

See [Node Graph API](Node-Graph-API) for the full model and extension surface, and [Dockable Editor Windows](Dockable-Editor-Windows) for moving the window around.

## Headless checks

```bash
DivisionEngine.Editor.exe --cli nodetest
```

This exercises the registry, typed connections, evaluation, cycle rejection and serialization, and exits non-zero on failure.

## Limits

- Graph evaluation is CPU-only; there is no GPU or shader-graph backend.
- The SDF nodes are preview-only and do not add objects to the rendered world.
- A graph registered node type is identified by its full type name; renaming the class invalidates existing files unless the old type is kept for migration.
- The example window is the only node-editor window in the catalog.
