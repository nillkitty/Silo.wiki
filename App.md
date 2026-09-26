## Application UI
The following describes each component of the user interface and its extensibility.
### Menu Bar
The menu bar for the application window contains Menus which correspond to each scope or target.
* The **File** and **Help** menus are handled by the **App**
* The **Edit** menu is delegated to the current Editor (if any)
* The **View** menu is delegated to the current pane/view
* The **Silo** menu corresponds to the active Silo that's open
* The **Connection** menu changes to reflect the connection of the selected node in the navigation tree.  
* The **Node** menu changes to reflect the selected node in the navigation tree.
* The **Tools** menu has static options handled by **App** and extension items contributed by any loaded extension(s).
* Extensions may add additional menus bound to the app, connection, node, editor, or view.

### Navigation Pane

#### Nav View Selection
There are several views available for the navigation tree which can be selected with the nav selection.

#### Nav Pane
The navigation pane is the primary tree view which contains root connection nodes and their expanded descendants.  See [Node](Node) for more details on tree nodes.

The selected node influences a number of other UI elements:
* The URI and connection name of the selected node are in the status bar.
* The Node menu changes to reflect options from the type of node currently selected.
* The Actions, Details, and Summary panes reflect respective information related to the selected node

### Data View
The data view is the default document pane which opens to drill into a connected data node. 
#### Address Bar
Shows the URI, type, cache status, and freshness of the current scope, with options to refresh, bookmark, and navigate back/forward/in/out
#### Source Nav
An inner navigation tree based on the connected data source such as tables, views, etc.  the selected source item dictates the context of the data in the *Data Viewport*
#### Header Bar
Shows data general to the connected data source; remains static as the selected osurce nav item changes (versus the data viewport)
#### Data Viewport
Shows data relevant to the item selected in the *Source Nav*, such as table rows, or lists of items in a catalog, etc.
#### Footer
Contains aggregate information for the entire selected table, view, or other scope.
### Metaverse View
The metaverse view shows the overall connected metaverse with the following panes:
#### Meta Schema
Allows design or veiw of the metaverse types, fields, and other metainstances.
#### Meta Objects
Allows browsing and manipulation of active metaverse objects.
### Data CLI
A terminal-like REPL where text-based commands can be used and piped together for rapid interaction with the silo.
### Inspector View
A pluggable inspector window which is unique to the type of the selected navigation tree node.
### Tool Windows
These are tool windows which can be positioned, closed, or re-opened via the *Tools* menu.
#### Terminal
An integrated terminal used to run scripts and out-of-proc actions.
#### Actions Bar
A pane showing all of the actions which are valid on the selected node.
#### Visualizer
Uses visualization plugins to show a custom visualization of the selected node or one of its visualizable ancestors.
#### Details
Uses pluggable detailers to outline detailed information about the selected node.
#### Summary
Uses pluggable summarizers to summarize the selected node and its descendants.
### Status Bar
The status bar shows:
| Name | User Level | Description | 
|--|--|--|
| Silo | All | The current Silo name
| Connector |  Author | The selected node's connector type/name
| Connection | Author | The selected node's connection state
| URI | Advanced | The URI of the selected node
| Type | Advanced | The type of the selected node
| Status | Advanced | Status of current/last operation
| Elapsed | Author | ELapsed time during an operation
| Alerts | All | Summary of alerts

Additional status bar items can be added via extensions.
