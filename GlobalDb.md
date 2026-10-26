## Global Database (`z.db`)
> **Status: Current.** Checked against `DbModel/Global` and `SqliteSchema.cs` on 2026-10-25.

The Global database is the only file required in every Silo. It holds the Silo's identity, its users, and everything configured directly by the user rather than synced from a connected source.

### Header
A singleton table (one row) holding the Silo's own identity: its file `Type`, `Created`/`Modified`/`Opened`/`LastCheck` timestamps, `Version`/`Build`, and `Creator`/`Owner`.

### Tables
| Table | Description |
|--|--|
| `User` | The identity of each user that's been authorized to open (and has successfully opened) the Silo. Captures `Domain`, `Name`, and OS `SID`, plus whether the entry is a `Group`. |
| `Connection` | A configured connected system — one row per destination (`DisplayName`, `SourceUri`). |
| `Location` | A stored location (`Uri`, `DisplayName`). |
| `Node` | Navigation tree nodes as configured by the user — one row per node (`Name`, `Uri`, `IconUri`, `Expanded`). Wrapped at runtime by a `SiloNode` view-model that adds parent/child navigation and expansion state. |
| `Pref` | A user preference — one row per preference key (`Key`/`Data`). |
| `Secret` | A stored secret blob — one row per record (`Key`/`Data`, opaque bytes). Secrets are sealed with a data key that is itself kept here (as a `datakey` row) locked by a secret protector (Windows DPAPI by default). |
| `File` | Other files bundled in the Silo — one row per file (`Filename`, `Type`, `ExpectedSize`, `Crc32`). |
| `Window` | Tracks window position and size — one row per window type. |
| `Audit` | Tracks changes — one row per audited event (`TimeUtc`, `User`, `Message`). |
| `Authorization` | A delegated authorization granted to a user (`AuthorizedUser`, `AuthorizingUser`, `Level`). |
| `Assembly` | A reference to an assembly to be loaded at load time (`AssemblyName`, `SourceUri`, `Critical`). Loading them is *(planned)*: this version of Silo doesn't run code from Silo files. |
| `Diagram` | A draw.io diagram kept in the Silo: `Name`, `Kind` (e.g. `canvas`), the `Profile` (restriction set) it opens with, optional per-diagram `OptionsJson`, the draw.io `Xml`, `Created`/`Modified`. |
| `DataBinding` | A live value the Silo samples while open (`Name`, `Source` such as a `perf:` performance counter, `Interval`, `Enabled`, `Description`); diagram cells show it with a `{bind:Name}` token. |
| `SaveLog` | One row per save (`SavedUtc`, `Sequence`, `Format`, `User`, `Machine`, `Source`, `Note`, and `PreviousHash`, the hash of the file before the save, so the rows form a chain). |
| `Stored` | Values of any shape kept as text, one row per key and person (`Key`, `Data`, `Format`, `TypeName`); a row with no user is the Silo's shared one. Backs `Stored<T>`: saved characters, strings, your own constants (`your:…`), shortcut bindings. |

Most of the original tables (all but `Header`, `User`, `Diagram`, `DataBinding` and `SaveLog`) descend from a common `TimedUserEntity` shape, so each row also carries the `User` who owns it plus `Created`/`Modified` timestamps.

### Enums
**`SiloFileType`** — what kind of file/database a `File` (or the Silo's own `Header`) entry is: `Content`, `StubDb`, `GlobalDb`, `UniversalDb`, `MetaverseDb`, `WorldDb`, `TempDb`.

**`SiloUserLevel`** *(flags)* — access level granted by an `Authorization`: `None`, `Read`, `Write`, `Author`, `Develop`.

### See Also
* [Databases](Databases)
* [Stub Database](StubDb)
* Multi-User
