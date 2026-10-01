## Tree Nodes
**Nodes** are an important part of the Silo architecture, even if you never use the Navigation Tree.  Instances of *Node* not only represent nodes in the navigation tree, but represent an arbitrary management surface exposed by the [Connector](Connector).

Some of the other ways a Node impacts the operation of the app: 
* The selected node effects:
    * The selected Connection and Connector
    * The contents of several panes:
         * The *Selected Item* pane
         * The *Summary* and *Details* panes
    * The contents and name of the *Node* menu
    * Shortcut keys for commands in the *Node* menu.
    * The *Selection* segment of the status bar
     as well as the app title bar and taskbar button.

* The selected node is changed when:
    * The user clicks on a different node
    * The selected node is removed
    * The navigation view changes
    * Switching active Silos 
    * Switching the active document pane

