
### Navigation Pane
> **Status: Partly implemented.** "Today" describes the Explorer as it is. The toolbar, view selector, global search and navigation views further down are the design and are *(planned)*.

#### Today
The **Explorer** pane (dockable; *View → Explorer*) shows the active Silo as a tree:
* the Silo's own items (saved objects, secrets, preferences: the **LocalSilo** node)
* **Local**: the built-in local world, with its **Tables**
* **Diagrams**: draw.io diagrams kept in the Silo
* **Data bindings**: live values the Silo samples
* **Types**: the Silo's **Enums** and **Syntaxes**
* the Silo's **connections**, each with its own subtree, and pending connections that couldn't be restored
* anything else the Silo's node providers add

Each node shows an icon with a small badge for the database it lives in. Selecting a node shows its details in the **Properties** pane and previews its view in a document tab; double-click pins the tab. Right-click (and the **Node** menu, and the toolbar) offers the node's commands. **Refresh** (F5) re-reads a node that loads its children on demand, or rebuilds the tree. What is expanded and selected is remembered in the Silo when *Remember Explorer Tree* is on.

The app navigation fly-out on the far left switches between [App Views](AppView).

#### Design *(planned)*
The navigation pane consists of:
* A **Navigation Toolbar** that can be extended by the active silo.
* **Navigation View** selection dropdown and controls
* The **Global Search** input box and controls
* The **Navigation Tree**, showing the active *Navigation View*

#### Navigation Toolbar
The toolbar contains these buttons:
* **New Connection** =  opens the new connection window.
* **Disconnect / Connect / Cancel** tri-state toggle
* **Sort First Level** 
* **Sort All Levels**
* **Collapse to First Level**
* **Expand All One Level**
* **Voew Settings** dropdown button with menu items:
    * **Save as new View...**
    * **Delete Current View** 
    * **Start Tree from Here**: toggle button, which -- if clicked while a node is selected -- hides everything that is an ancestor of the selected node, making it the new root node for its lineage/tree of nodes.  When toggled off, the full tree of nodes returns.

    * **Create View from Here**: creates a persistent view (in the View selector drop down) which only contains the item selected at the time it was built.

#### Navigation View Selector
This section consists of:
* A 'Home' button which switches back to the default view.
* A dropdown view selector which allows selection from all available views.

#### Global Search
This section consists of:
* A *Global Search* input box
* A *Search* button (though `ENTER` works too) 
* A drop-down button that displays a menu of search settings:
    * ✓ Search Names
    * ✓ Search Descriptions/Tooltips
    * ✓ Search Connected Data
    *    Search Metadata
### Navigation Tree *(planned)*
#### Default Nav View
The default navigation tree consists of (in order):
* *Any pinned items*
* Recent items container
* Bookmarked items container
* *Root level connections*

Any newly established connection not requested to be rooted as a child of an existing node will be created in the tree root (below the bookmarks container).

By default, the first level is auto-expanded, but the user can manually expand subsequent nodes, and in some cases, recursively expand the entire tree.

#### Specialized Nav Views
Extensions can implement `INavigationView` to provide a custom navigation view;  the selector at the top of the navigation pane can be used to switch between all available views.

Custom views can:
* Prevent ordering, removing, renaming, expansion,
or inspection of nodes.
* Override the child items for a node
* Override the actions and menu items for a node
* Override the node text and icon 

### See Also
* [Tree Nodes](Node)
* [Connection](Connection)
* [Connector](Connector)
