## Application UI
> **Status: Partly implemented.** The menu bar, the Explorer, the Properties and Toolbox panes, document tabs and the status bar exist as described under "Today". Everything marked *(planned)* is a design that isn't built yet.

The following describes each component of the user interface and its extensibility.

### Menu Bar
**Today** the menu bar has these menus:
* **File**: new, open and open-from-URL, save and save as, close, exit. Handled by the **App**.
* **Silo**: commands for the active Silo: new connection, new credential, convert to archive format, *Add Data → Tabular* (rich text, plain text, typed columns, from clipboard), *Export/Backup* (logs, state, all) and *Import → Data*. Greyed out when no Silo is open.
* **Edit**: undo, redo, cut, copy, paste, paste as new table, delete, select all; routed to whatever has focus.
* **View**: theme (light, dark, system), user level (User, Author, Developer, Debug, see [Modes](Modes)), the Explorer, Properties, Toolbox and Selected Item panes, the toolbar (show, customize, reset), and reset window layout. Tables popped out into their own windows are listed at the end.
* **Node**: the commands of the node selected in the Explorer, filled in each time it opens. The same commands are on the Explorer's right-click menu and on the toolbar.
* **Analysis**: one entry per [Lab](Labs).
* **Tools**: one entry per registered `ITool` (Unicode Explorer, the draw.io canvas, the connection diagram, the icon viewer…), plus *Break Debugger*.
* **Help**: *About Silo*.

*(planned)* A **Connection** menu reflecting the connection of the selected node, and menus contributed by extensions.

### Navigation Pane
**Today** the left side of the window has:
* the **app navigation** fly-out (see [App Views](AppView)), and
* the **Explorer** pane: the tree of the open Silos, their connections and what they hold. See [Navigation](Navigation) and [Node](Node).

The selected node influences:
* the **Node** menu and the toolbar's node commands
* the **Properties** pane (the node's details)
* the document tab that previews the node's view (double-click pins it)

*(planned)* The URI and connection of the selected node in the status bar; Actions, Details and Summary panes.

### Data View *(planned)*
The data view is the planned default document for drilling into a connected data node.
#### Address Bar
Shows the URI, type, cache status, and freshness of the current scope, with options to refresh, bookmark, and navigate back/forward/in/out
#### Source Nav
An inner navigation tree based on the connected data source such as tables, views, etc.  the selected source item dictates the context of the data in the *Data Viewport*
#### Header Bar
Shows data general to the connected data source; remains static as the selected source nav item changes (versus the data viewport)
#### Data Viewport
Shows data relevant to the item selected in the *Source Nav*, such as table rows, or lists of items in a catalog, etc.
#### Footer
Contains aggregate information for the entire selected table, view, or other scope.

### Metaverse View *(planned)*
The metaverse view shows the overall connected metaverse with the following panes:
#### Meta Schema
Allows design or view of the metaverse types, fields, and other metainstances.
#### Meta Objects
Allows browsing and manipulation of active metaverse objects.

### Data CLI *(planned)*
A terminal-like REPL where text-based commands can be used and piped together for rapid interaction with the silo. (Each [Lab](Labs) already has a small terminal of its own, and `silo <command>` runs in command mode, but there is no Data CLI.)

### Inspector View *(planned)*
A pluggable inspector window which is unique to the type of the selected navigation tree node. (`IInspector` is declared; nothing implements it.)

### Tool Windows
**Today** these panes can be docked, floated, closed and reopened from the **View** menu: **Explorer**, **Properties**, **Toolbox** and **Selected Item**. Tools (the **Tools** menu) open as panes or windows of their own.

*(planned)*
#### Terminal
An integrated terminal used to run scripts and out-of-proc actions. (`ITerminalProvider` is declared; nothing implements it.)
#### Actions Bar
A pane showing all of the actions which are valid on the selected node.
#### Visualizer
Uses visualization plugins to show a custom visualization of the selected node or one of its visualizable ancestors. (`IVisualizer` is declared; nothing implements it.)
#### Details
Uses pluggable detailers to outline detailed information about the selected node. (`IDetailer` is declared; nothing implements it.)
#### Summary
Uses pluggable summarizers to summarize the selected node and its descendants. (`ISummarizer` is declared; nothing implements it.)

### Status Bar
**Today** the status bar shows, left to right:

| Section | Description |
|--|--|
| Status | The last result, or the operation in progress ("Opening …", "Opened … in 331 ms") |
| Event | The last app event |
| Tasks | Background tasks running |
| Silo | The active Silo's name (with `*` when it has unsaved changes), or "No active Silo" |
| Silos | How many Silos are open |
| Memory | Process memory, managed memory and GC counts; right-click to collect garbage |

*(planned)* These sections, by user level:
| Name | User Level | Description |
|--|--|--|
| Connector |  Author | The selected node's connector type/name
| Connection | Author | The selected node's connection state
| URI | Advanced | The URI of the selected node
| Type | Advanced | The type of the selected node
| Elapsed | Author | Elapsed time during an operation
| Alerts | All | Summary of alerts

*(planned)* Status bar items added by extensions.
