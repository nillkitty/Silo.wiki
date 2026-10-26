## Tree Nodes
> **Status: Partly implemented.** Nodes exist as described in the first paragraph. Today the selected node drives the **Node** menu, the right-click menu, the toolbar's node commands, the **Properties** pane and the document tab preview. Items below marked *(planned)* don't exist yet.

**Nodes** are an important part of the Silo architecture, even if you never use the Navigation Tree.  Instances of *Node* not only represent nodes in the navigation tree, but represent an arbitrary management surface exposed by the [Connector](Connector).

Some of the other ways a Node impacts the operation of the app: 
* The selected node effects:
    * The selected Connection and Connector *(planned)*
    * The contents of several panes:
         * The *Selected Item* pane
         * The *Summary* and *Details* panes *(planned)*
    * The contents of the *Node* menu (renaming the menu after the node is *(planned)*)
    * Shortcut keys for commands in the *Node* menu.
    * The *Selection* segment of the status bar *(planned)*
     as well as the app title bar and taskbar button *(planned)*.

* The selected node is changed when:
    * The user clicks on a different node
    * The selected node is removed
    * The navigation view changes *(planned)*
    * Switching active Silos 
    * Switching the active document pane

