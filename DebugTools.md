# Debug and Diagnostic Tools
> **Status: Partly implemented.** What exists today is listed first. The modifier-key tooltips and the per-mode adorner colours further down are the design and are *(planned)*.

## Today
| Gesture | User level | What it does |
|--|--|--|
| Ctrl+right-click | Author and up | Opens the pink **design menu** for whatever is under the mouse: the settings that item exposes (icon size, palette options, pane restrictions, file settings…). Developer and Debug levels add their own items. |
| Hold Ctrl+Shift and hover | Any | Shows a pink tip saying what is under the mouse (name, type, the element and model behind it) and what its right-click menu is built from: the objects asked for commands and the types checked for registered command providers. |
| *Tools → Break Debugger* | Any | Breaks into an attached debugger. |
| Debug level | Debug | Shows the **debug adorners**: the model's type name drawn on the controls that show it (pink background, black text). |

Set the user level with *View → User Level*; see [Modes](Modes).

## Tooltips *(planned)*
Use different modifier keys to change the tooltip that a given item provides:
| Modifiers | Color | Contents |
|--|--|--|
| None | Normal | Node Name and Description
| Shift | Blue | Model Minidump
| Ctrl  | Green | Control Minidump
| Shift+Ctrl | Cyan | Control Model (DataContext) Minidump
| Alt | Red | Command/Item Minidump
| Shift+Alt | Magenta | Command Param Minidump
| Ctrl+Alt | Yellow | Interfaces
| Shift+Ctrl+Alt | Black | URIs

(Shift+Ctrl is taken today by the context-menu inspector above.)

## Adorners *(planned)*
| Mode | Color | Description
|--|--|--|
| Author | Pink   | Highlights authorable items when holding Ctrl+Shift
| Dev    | Purple | Highlights traceable items when holding Ctrl+Alt
| Debug  | Black  | Show Debug Adorners
