## Common Terms & Property Names
> **Status: Planned.** This is the naming convention the platform is meant to follow; most of these properties don't exist yet. In the code today: `DisplayName` and `TypeName` are used widely; `Icon` is an `IconRef` (an icon key such as "Plug", or a picture's address), not an `ImageSource`; `IsSelected`, `IsEnabled` and `IsVisible` exist on the view models that need them. `Vuri`, `Auri`, `Nuri`, `IsInView`, `IsAuthorOnly`, `IsDebugOnly` and `IsVisibleWhenReadOnly` don't exist; author and debug visibility is decided by the user level (see [Modes](Modes)).
We use standard terminology across the entire platform so you can navigate the architecture intuitively with minimal need for documentation.

| Name | Type | Description |
|------|--------|-----|
| DisplayName | string | The name which is shown in the UI;  it is typically user-editable,  but will fall back to the item's **Name** if *DisplayName* is null.
| TypeName | string | The display name for the type of item represented by the node.  *TypeName* is never related to the actual .NET type of things. |
| Icon | IconRef | The icon shown in the UI,  which falls back to the icon for the item's type if *Icon* is null.
| IsSelected | bool | Whether something is selected (like the selected item in a ListBox, GridView, ListView, TabControl, ComboBox, etc.)  Setting this property (where supported) has different effects based on the value of *SelectionMode*
| SelectionMode | SelectionMode | Either *Single*,  *Multiple*, or *Extended*
| IsEnabled | bool | WHether the item is normal or disabled ("grayed out") 
| IsVisible | bool | Whether the item has a Visibility of Normal (true) or the item is hidden (false).  This property is unrelated to whether something is actually on screen and unobstructed.
| IsInView | bool | Whether the item is actually on-screen in an active window and scrolled into view
| IsReadOnly | bool | A flag which prevents changes to an item *above and beyond* all other access control mechnisms.
| IsResdable | bool | Effective visibility for the current user on the actual item.  
| IsAuthorOnly | bool | If true, the item only appears in author mpde. |
| IsDebugOnly | bool | If true, the item only appears when Debug Mode is enabled.
| IsVisibleIWhenReadOnly | bool | Normally items which cannot be changed are *disabled* (see *IsEnabled*) but if this is `true`, the item is hidden when not writable.
| Vuri | Uri | The virtual URI of the item (within its own Connector's namespace)
| Auri | Uri | The physical URI of the item (if any())
| Nuri | Uri | The URI of the node in the tree representing the item.

## See Also
* [URIs](Uris)
