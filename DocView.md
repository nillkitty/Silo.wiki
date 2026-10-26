## Document Views
> **Status: Partly implemented.** Document tabs work as described under "Today". The view kinds in the table further down are the design and are *(planned)*.

### Today
Documents open in tabs in the middle of the window, Visual Studio style:
* **Preview and pinned tabs.** Selecting a node previews its view in the single preview tab; double-clicking, or starting to work in the view, pins it.
* **One tab per thing.** Tabs are opened by key, so a table reached from the Explorer, from the Tables list and from the navigation fly-out is the same tab.
* **What opens in a tab:** a node's own view (its model implements `INodeViewProvider`: file previews, registry keys…), the [App Views](AppView), and tables (which can also be popped out into their own windows, listed in the **View** menu). Diagrams open in the draw.io canvas tool.

### Design *(planned)*
**Document Views** define the user interface surface area of the Window which is not a Pane nor Bar, the larger area in the center made up of tabbed document views.

The easiest way to open a document view is to double-click most nodes in the Navigation Tree.  Unless the node defines a default action with a higher priority,
the default action is to open the default document view for that node type.

*(planned)* Document tabs have a control that enables the Window to follow the selected node (or not).

### Built-In Document Views

| View | Description |
|----|---|
| Content View | The entire view is filled with a UI control or content from a PreviewProvider |
| List View | Displays a list view of the of the relevant node's children -- like MMC
| Editor View | Editor control fills the entire view.  (`IEditor<T>` is declared; nothing implements it)
| Designer | A split-capable viewport than can host code editor and/or a live preview  
| Diagram View | Displays the selected node and its relatives as a diagram
| Constructor View | A view made for handrcrafting objects and data structures
| Chat View | A chat-based interaction for AI or other collaboration
