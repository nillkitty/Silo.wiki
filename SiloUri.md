## Application URIs (`silo:`)
> **Status: Planned.** The `silo:` protocol isn't registered with Windows and none of these addresses are handled yet. Today the app is started with a file or URL instead:
>
> * `Silo.exe [/P] [path-or-url]` opens a `.silo` file or a Silo at a URL (`https://`, or a git repository: `git://`, `ssh://` or an `https://….git` URL). `/P` (also `-p`, `--solo`) opens it in its own process (a Solo Silo).
> * `silo help` and `silo version` run in command mode, with no window.
>
> Inside the app, `silo:` is used for internal identifiers; see [URIs](Uris).


| Prefix | Description |
|--|--|
| `silo:` | Opens the app
| `silo:nav/<uri>` | Open the app and navigate to a physical URI
| `silo:activate` | Brings the window to the front
| `silo:activate/<name>` | Sets the active silo (of those open in the window) |
| `silo:exit` | Exits the app
| `silo:relaunch` | Exits and re-opens the app 
| `silo:update` | Checks for and installs self-updates 
| `silo:action/<name>[/<args> ..]` | Invokes the specified action 
| `silo:menu/<menu path>` | Opens a menu/sub-menu, or invokes a enabled menu item 
| `silo:mode/<mode>` | Changes modes (see [Modes](Modes))
| `silo:/<silo spec>[/<type>[/<key>[/<view>]]]` | Traverses a Silo for a specific type, instance, or view |
| `silo:open` | Opens the Open Silo dialog 
| `silo:open/last` | Re-opens the most recent Silo 
| `silo:open/any` | Opens either the last Silo opened, otherwise creates and opens a new Silo 
| `silo:open/<uri>` | Opens the specified Silo from a `file:` or `https:` URL
| `silo:fetch//<host>/<path>` | Fetch a Silo from a remote HTTPS URL
| `silo:install/module` | Installs a signed and published extension | 
| `silo:install/theme` | Installs a signed and published extension | 
| `silo:import/<uri>` | Imports data from a URI into an open Silo 
| `silo:show/pane/<name>` | Opens the specified pane/palette |
| `silo:settings[/[<scope>/]<path>]` | Opens the Settings panel, optiomally navigating to a specific path for a given scope. | 
| `silo:show/dialog/<id>` | Opens the specified action dialog |
| `silo:change` | Opens the 'Modify' action on the app's MSI | 
| `silo:uninstall/app` | Triggers the app uninstall process | 
| `silo:focus?<guid>` | Focuses a node, control, pane, or window |

