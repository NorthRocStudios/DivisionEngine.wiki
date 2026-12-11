The node editor is a reusable graph window for building tools: typed ports, drag-to-connect wiring, pan/zoom, node search, an inspector, a 100-state undo history, CPU evaluation and JSON serialization. Two editor windows are built on it: the **Geometry Editor**, which is the geometry-nodes workspace, and **Node Editor (Example)**, a small demonstrator of the shared toolkit. Both use the same canvas, inspector, add-node catalog and file format; they differ in which node types they list and in what the graph is for.

## Windows

| Window | View model | Scope |
| --- | --- | --- |
| **Geometry Editor** | `GeometryEditorViewModel` | Geometry operators plus the `Control` and `Geometry Output` nodes, `.dsdf` import/export and a live shape preview. |
| **Node Editor (Example)** | `NodeEditorExampleViewModel` | A starter graph built from the shared value, math and input nodes only. No geometry operators, no preview pane and no document format. |

The example window is a reference implementation: its starter graph drives an `Add` from two `Float` constants and converts a `Vector 3` Euler angle to a quaternion and back to Euler. The Geometry Editor replaces that graph with a starter box whose corner rounding is driven by a `Control`, a `Set Material` node and a `Geometry Output`. See [Geometry Editor](Geometry-Editor) for the geometry workspace, its preview pipeline and the DSDF conversion rules.

## Opening it

- **View → Geometry Editor** opens the geometry workspace.
- **View → Examples → Node Editor (Example)** opens the demonstrator. The View menu lists example windows under an **Examples** submenu so they read as demonstrations rather than production tools.
- The **+** button on any tab group lists the windows allowed in that group's zone. Every catalog window accepts every zone except the example, which is offered only to centre groups.
- Opening a window that is already open focuses its tab; **Duplicate Tab** deliberately creates a second, independent instance.
- Double-clicking a `.dsdf` file in the Assets window opens it in a new Geometry Editor tab titled with the document name (`GeometryEditorLauncher.OpenDocument`).

## Node library

Every node editor lists the shared catalog: **Input** (`Float`, `Vector 3`, `Vector 4`, `Color`), **Math** (`Add`, `Subtract`, `Multiply`, `Divide`, `Modulo`, `Round`, `Lerp`, `Inverse Lerp`, `Split Vector 3`, `Quaternion to Euler`, `Euler to Quaternion`) and **Math/Trig** (`Sin`, `Cos`, `Tangent`, `Asin`, `Acos`, `Atan`).

The Geometry Editor adds the geometry operators — Primitives, Transforms, Combine, Modifiers, Repetition, Fractals and Material — plus the `Geometry/Parameters` category (`Control`) and `Output` (`Geometry Output`). Geometry operators, the output node and the control node are never listed in the example window. See [Node Graph API](Node-Graph-API#built-in-nodes) for the full table, the typed-port rules and the polymorphic numeric ports.

## Canvas controls

| Input | Action |
| --- | --- |
| Left-drag empty space | Marquee select; hold `Ctrl` to add to the selection |
| Middle-drag or `Alt`+left-drag | Pan |
| Mouse wheel | Zoom around the cursor (5% to 250%) |
| Drag a node | Move the selection; snaps to the 20-unit grid when snapping is on |
| Drag from an output port | Start a wire; drop it on a compatible input to connect |
| Drag from a connected input | Detach the wire and keep dragging from its source |
| Drop a wire on empty space | Cancel the connection |
| Click a numeric or boolean value field | Scrub it horizontally; `Shift` is fine, `Ctrl` is coarse, a plain click flips a boolean |
| Click a colour swatch or vector field | Select the node and reveal the side panel |
| Right-click a node or port | Duplicate, Delete, Frame Selection |
| Right-click a wire | Delete Connection, Select Source Node, Select Target Node |
| Right-click empty space | Add Node search, then the add-node catalog grouped by category |
| `Delete` / `Backspace` | Delete the selection |
| `Ctrl+A` | Select all nodes |
| `Ctrl+D` | Duplicate the selection |
| `Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z` | Undo / redo |
| `F` / `Home` | Frame the selection / frame all |
| `Ctrl+S` / `Ctrl+O` | Save / open a `*.nodegraph.json` graph |
| `Esc` | Close the search, cancel a drag, or clear the selection |

Node titles, port labels, value fields and the background grid scale with the zoom, and below about 42% zoom the node title, port labels and value text are not drawn, so a large graph reads as blocks of surfaces and port dots. An empty graph draws its own hint pointing at right-click and `Space`. The inline value fields edit the input port defaults of unconnected inputs; the rows below the ports are the reflected `[NodeProperty]` parameters.

## Inspector and evaluation

The toolbar has open, save, import/export, undo, redo, **Add Node** (opens the search at the viewport centre), frame all, zoom out, a zoom readout, zoom in, **Evaluate**, and a toggle for the whole side panel. The import and export buttons appear only in windows that declare a document format, which today is the Geometry Editor. The search box filters on menu path, node name and description, `Enter` adds the first match, and `Esc` closes it. There is no status strip: transient messages such as `Connected A.Value to Add.A.` or a rejected connection stay on the view model's `StatusText` for tooling and tests, which is what keeps the vertical space for the canvas and side panel.

The side panel is a fixed 320px column holding the preview pane (windows that have one) above the inspector. The inspector follows the selection:

- Nothing selected: graph name, node count, connection count and catalog size.
- One node: icon, name, menu path and description, then the editable input ports (respecting each port's range and step; a connected port instead shows its source wire with a disconnect button), the `[NodeProperty]` fields, and the output list. Node names are fixed because they name the operation.
- Several nodes: the selection list plus Duplicate, Delete and Frame Selection.
- A wire: both endpoints plus Delete Connection, Select Source and Select Target.

Inputs that are not connected use their port defaults, so a node can be configured entirely from the graph. Values edited with the inspector and values scrubbed on the canvas go through the same setters and the same undo steps.

**Evaluate** runs a topological evaluation of the whole graph: every output of every node is pulled, and a node with no outputs is evaluated once as a sink. The result is exposed as `EvaluationSummary` (`Evaluated N nodes in X ms`) and `HasEvaluationError` on the view model; it is not written to the log. A graph that still contains a cycle (which the connection rules prevent) reports the cyclic nodes as skipped instead of evaluating them, and a node that throws contributes its message to the error list rather than aborting the run.

Connection attempts are validated by the model before anything changes. A rejected wire leaves the graph untouched and writes the reason to `StatusText`, for example `A node cannot connect to itself.`, `That connection would create a cycle.` or `Color cannot connect to Float.`

## Files

Graphs serialize to `*.nodegraph.json` (the open dialog also accepts `*.json`) through `NodeGraphSerializer`. The format is a versioned JSON document holding the graph id and name, one entry per node (type id, name, position, input port defaults, `[NodeProperty]` values) and the output-to-input connection list. Node types are resolved through `NodeTypeRegistry`, so an unknown type, a missing port or an unknown property fails the load with a `NodeGraphSerializationException` that carries one detail line per problem.

Undo history uses the same serializer: each step is a graph snapshot, capped at 100 steps, with rapid same-label edits coalesced. The Geometry Editor additionally reads and writes `.dsdf` while keeping the native `.nodegraph.json` as its working document.

## Extending the editor

- Derive from `NodeEditorWindowViewModel`, pass a graph name and icon to the protected constructor, and seed a graph with the protected `SetGraphModel(graph, markDirty, resetHistory)`.
- Override `CreateNodeViewModel(Node)` to give a node type a custom in-node visualisation: return a `NodeViewModel` subclass that overrides `ContentHeight` and `DrawContent`. `ShapePreviewNodeViewModel`, which renders the thumbnail inside `Geometry Output`, is the reference implementation.
- Override `IsNodeTypeVisible(NodeTypeRegistration)` to scope a catalog, and set `HasDocumentTransfer` with `ImportDocument`/`ExportDocument` to add a document format. A window with a preview pane also overrides `OnViewAttached`, `OnPreviewSizeChanged` and the `OnPreviewPointerWheel`/`Drag`/`Reset` hooks.
- Add nodes with `AddNode(NodeTypeRegistration, x, y)` or the type-id overload, and wire ports with `ConnectPorts(a, b)`.
- Register node classes with `[NodeMenuItem("Category/Name", Description = "...", Icon = "...")]`, mark superseded types with `[NodeCatalogHidden]` so they stay loadable but leave the menus, and expose parameters with `[NodeProperty]`.
- The window catalog and the `App.axaml` data templates are compiled into the editor, so adding another node-editor window is an editor source change. Node types can come from other assemblies scanned with `NodeTypeRegistry.EnsureAssembly`; nothing in the editor scans project scripts for node types today.

See [Node Graph API](Node-Graph-API) for the full model and extension surface, and [Dockable Editor Windows](Dockable-Editor-Windows) for moving the window around the workspace.

## Headless checks

```bash
DivisionEngine.Editor.exe --cli nodetest
DivisionEngine.Editor.exe --cli geometrytest
DivisionEngine.Editor.exe --cli windowtest
```

`nodetest` exercises registry discovery, typed connections, numeric and trig evaluation, port defaults and coercion, cycle rejection, rotation conversion nodes and serialization round-trips. `geometrytest` covers the DSDF operator table, the requirement that every operator has an editor node, document import/export through a graph, the geometry preview and the Geometry Editor's document actions. `windowtest` covers the dock layout that hosts both windows. Each command exits non-zero on failure.

## Limits

- Graph evaluation is CPU-only; there is no GPU or shader-graph evaluation backend. The Geometry Editor's preview renders the exported DSDF document on DivisionCompute with a CPU fallback, but that is a property of the geometry workspace, not of graph evaluation.
- Node graphs do not feed the scene renderer. `SDFRenderSystem` builds its SDFs from ECS components (`SDFSphere`, `SDFBox` and the rest). A geometry graph becomes portable data only when it is exported to `.dsdf`, which the asset database loads as an `SDFAsset`, and no render system reads that document yet.
- A registered node type is identified by its full type name; renaming the class invalidates existing `*.nodegraph.json` files unless the old type stays registered for migration.
- Only the two catalog windows exist. A generic node window cannot be opened without a derived view model plus a catalog entry and a data template.
- Custom node visuals are code, not data templates: subclass `NodeViewModel` and return it from `CreateNodeViewModel`.
