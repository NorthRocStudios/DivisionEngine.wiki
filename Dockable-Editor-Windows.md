The editor is a dockable workspace. Every panel is a tab group in a tree of horizontal and vertical splits, so the workspace can be rearranged like Unity or Visual Studio: tabs move between groups, groups split on any side, and any tab can be floated into its own window. [Editor Layouts](Editor-Layouts) covers the built-in and saved arrangements and the locked Properties window; this page covers the docking mechanics themselves.

## Windows

`EditorWindowCatalog` is the single source of truth for the windows the editor can host; it feeds the **View** menu and every tab group's **+** flyout.

| Window | Default zone | Allowed zones |
| --- | --- | --- |
| World | Left | Every zone |
| Environment | Centre | Every zone |
| Assets | Bottom | Every zone |
| Console | Bottom | Every zone |
| Properties | Right | Every zone |
| Settings | Right | Every zone |
| Developer | Bottom | Every zone |
| Systems | Bottom | Every zone |
| Geometry Editor | Centre | Every zone |
| Node Editor (Example) | Centre | Centre only |

The zones are logical panel kinds (`left`, `center`, `right`, `bottom`), not screen positions. A group created by splitting inherits the logical zone of the group it came from, so a group split off a bottom panel still offers the bottom zone's windows. The **View** menu lists the production windows directly and puts the example windows under an **Examples** submenu; the only example today is **Node Editor (Example)**.

Opening a window that is already open focuses its existing tab; **Duplicate Tab** creates a second, independent instance. **View > Properties** is the exception and always opens a new inspector, so several can be locked to different objects.

## Docking

- **Drop on a group.** Dragging a tab over another group shows a five-zone compass: left, right, top and bottom create a new tab group on that side, and the centre merges the tab into the existing group. A drop counts as an edge drop within 28% of that side of the content area; the tab strip itself always counts as the centre, so dragging across tab headers reorders instead of constantly offering a split.
- **Tab order.** A centre drop shows a white insertion line at the position the tab will take, and dragging within one group reorders its tabs.
- **Release targets.** Releasing over the desktop floats the tab into its own window. Releasing over a dock window but outside a tab group (the toolbar, the status strip, a splitter) cancels the drag and the tab snaps back.
- **No dragging needed.** A tab's context menu offers **Move to New Group** with Left, Right, Above and Below, and **Float Tab**.
- **Float and dock back.** Floating tabs live in normal top-level windows with their own tab strip, position and size; they can be moved to another monitor or dragged back onto any dock group, where an edge drop splits and a centre drop merges. Closing a floating window closes its tabs.
- **Floating placement.** New floating windows are cascaded from the main window instead of stacking on the same spot, and all placements are clamped to the current working area so a layout saved on a disconnected monitor still appears on screen.
- **Resize.** Splits are resized with the same splitters as before and nest to any depth. A child is stored either as a fixed pixel size (the side panels of the default layout) or as a proportional star (the centre viewport and most drag-created splits).
- **Empty groups.** A group whose last tab is moved or closed is removed and its space goes to its siblings. An empty group that is still present keeps its header, shows an "Empty tab group" hint, can be filled from its **+** flyout, and can be removed with its **×** button. The last group of the main window is always kept so there is somewhere to open a window.

## Tabs and the tab strip

- The **+** button opens the same catalog as **View**, filtered to the group's allowed zones, and adds the chosen window as a new tab in that group.
- The **maximize** button fills the dock area with that tab group and turns into a **minimize** button that restores the previous splits. It is hidden when the surface only holds one group, which is why a floating window shows only the **+** button. Opening or focusing a window that lives in a hidden group restores the normal tree first.
- Tabs are dragged to reorder them, middle-clicked to close them, and scrolled with the wheel when the strip overflows.
- The tab context menu offers **Close**, **Duplicate Tab**, **Float Tab** (docked) or **Dock Tab** (floating), **Move to New Group** with Left/Right/Above/Below, and **Close Tab Group**.

## Animations

The animations are deliberately short and apply only to docking actions; the tab and window design itself does not change.

- A new split grows from the drop point (about 170 ms) while the new tab group fades in (150 ms).
- The five-zone compass fades in and out (90 ms); the white insertion line follows the pointer for a centre drop.
- Selecting a tab cross-fades the tab content, and closing a tab collapses and fades its header while the remaining tabs slide into place (about 180 ms).
- Floating windows fade in on open (140 ms) and fade out on close (90 ms).

## Persistence

Layouts are saved with the project as a dock tree plus the floating windows' bounds. Each node stores its split orientation and the size of every child (pixel or star); each group stores its logical zone, its tab type names in order, its selected tab and any per-window state (currently the Properties lock). Window types are stored as the view model class name without the `ViewModel` suffix, for example `WorldWindow`; a type that no longer exists is reported in the log and skipped, so an old project still opens.

The layout is captured when the project is saved, when the project is closed and when the main window closes. Autosave writes the project and world data only, so an autosave does not move the saved layout.

Projects saved by earlier builds still open with their original four-panel layout: the old `LeftTabs`/`RightTabs`/`CenterTabs`/`BottomTabs` fields are converted to a dock tree on load, and the current layout is also written back to those fields for older builds. See [Editor Layouts](Editor-Layouts) for the presets, the custom layout store and the locked Properties window.

## Headless checks

```bash
DivisionEngine.Editor.exe --cli windowtest
```

The suite builds layouts without a window and covers the default and legacy layout shapes, splits in every direction, tab moves and reorders, empty-group collapse (including the rule that the last group of the main window survives), floating groups and docking back, the rule that a dock-back target is never a floating group, independent floating selections, JSON project round-trips, legacy field writing, unknown window types and empty floating groups, the drop-zone and insertion-index geometry including same-group reorder compensation, catalog duplication, the Systems and Geometry Editor catalog entries, and layout invariants after mixed operations.

It also covers the built-in presets, the custom layout store and a few editor controls that the layout exposes; [Editor Layouts](Editor-Layouts) lists the preset, custom-layout, Properties-lock and real-editor checks. The command exits non-zero on any failure.
