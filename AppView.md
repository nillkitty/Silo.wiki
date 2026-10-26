## App Views
> **Status: Partly implemented.** The views below are in the app navigation fly-out (`Nav/AppNavTree.cs`), but most open a placeholder for now. The `silo:nav?…` addresses are *(planned)*: nothing handles them yet.

**App Views** are the high-level views reached from the fly-out navigation on the left of the window; they are mutually exclusive. "Placeholder" means the entry is there but its page says it isn't built yet; "empty list" means a list with the right title and no data behind it yet (`Views/EntityListView.cs`).

| Category | View | Today | Planned URI |
|--|--|--|--|
| (top) | Recent | Recent Silos list | |
| Silo | Search | Placeholder | `silo:nav?Silo/Search`
| Silo | Universe | Placeholder | `silo:nav?Silo/Universe`
| Silo | Worlds | Empty list (not wired to data yet) | `silo:nav?Silo/Worlds`
| Silo | Data Sources | Empty list (not wired to data yet) | `silo:nav?Silo/Data`
| Silo | Tables | Tables typed or pasted into the Silo | |
| Silo | Visualization | Placeholder | `silo:nav?Silo/Visualization`
| Silo | Analysis | Placeholder | `silo:nav?Silo/Analysis`
| Silo | Monitoring | Placeholder | `silo:nav?Silo/Monitoring`
| Silo / Schema | Internal | No view yet | `silo:nav?Silo/Schema/Internal`
| Silo / Schema | World Space | Placeholder; lists sample world names, not the Silo's own | `silo:nav?Silo/Schema/World`
| Silo / Schema / Metaverse | Types, Fields, Indexes, Sync | Empty lists (not wired to data yet) | `silo:nav?Silo/Schema/Metaverse/…`
| Silo / Schema / Metaverse | Lifecycle | No view yet | `silo:nav?Silo/Schema/Metaverse/Lifecycle`
| Silo / Schema | Data Handling (group) | Holds the entries below | `silo:nav?Silo/Schema/DataQuality`
| Silo / Schema / Data Handling | Syntaxes | Syntax list and editor | |
| Silo / Schema / Data Handling | Enums | Enum list and editor | |
| Silo / Schema / Data Handling | Data Shape, Duck Typing, Unstructured Data, Units, Schema Style, Synonyms, Visualization | No view yet | |
| Connections | Status, Movements | No view yet | |
| Connections | Providers | Empty list (not wired to data yet) | |
| Connections | Destinations | Empty list (not wired to data yet) | |
| Connections | Credentials | Credential list | |
| Connections | Jobs | Placeholder (Job Controller) | |
| Connections | Connector Space | Placeholder | |
| Settings / Silo Settings | Assemblies, Branding, Security/Scripting, Snapshots, Backup/Restore, Providers, Network & Energy, Auditing & Undo, Data Transfer, Startup Layout, Keyboard | No views yet | `silo:nav?Silo/Settings`
| Settings / Owner Settings | Access Control, Encryption | No views yet | `silo:nav?App/Settings/Owner/…`
| Settings / User Settings | Developer Settings, Display Preferences, Personalization | No views yet | `silo:nav?App/Settings/…`
| Settings / App Settings | Auto-Update, Registered Handlers | No views yet | `silo:nav?App/Settings/…`
| App | Performance | Placeholder | `silo:nav?App/Performance`
| App | Inbox | Placeholder (Notifications & Alerts) | `silo:nav?App/Inbox`
| App | Profile | Placeholder | |

*(planned)* From the original design, not in the fly-out yet:

| Category | View | Uri |
|--|--|--|
| Silo / Schema / World | @, Scope, Types, Fields, Mapping (per world) | `silo:nav?Silo/Schema/World/world_name/…`
| Silo / Schema / Metaverse | Relationship, Events | `silo:nav?Silo/Schema/Metaverse/…`
| Silo / Universe | @, Type, View (per type) | `silo:nav?Silo/Universe/type_name/…`
| Connections | New, [Connection] | `silo:nav?Silo/Connections/…`
