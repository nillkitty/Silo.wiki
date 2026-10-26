## Databases
> **Status: Current.** Checked against `DbModel/Sqlite` on 2026-10-25.

A Silo stores its data in several SQLite databases, each with its own role. (This is the on-disk layer underneath [Connected Data](Data).)

### Storage formats
A `.silo` file comes in one of two formats; both hold the same tables:

| Format | What the file is | How the databases are kept |
|--|--|--|
| **Simple** (default for new Silos) | One SQLite file | Every database is a set of tables in that one file, under a prefix: `[main].[Header]`, `[main].[x_Scalar]`, `[main].[w_acme_World]` |
| **Archive** | A zip of several SQLite files | One file per database, extracted to a working folder and attached under an alias: `[x].[Scalar]`, `[w_acme].[World]` |

New Silos are Simple unless *New Silos use the archive format* is checked: at Author level, Ctrl+right-click anywhere in the window. The setting is saved in `%AppData%\Silo\filesettings.json`. **Silo → Convert to Archive Format** converts an open Silo. When a Simple Silo is opened, Silo works on a copy, so the original file is never locked.

| Archive file | Alias | Database | Purpose |
|--|--|--|--|
| `z.db` | `main` | [Global Database](GlobalDb) | Header, users, connections, locations, preferences, secrets, nodes, windows, audit, authorizations, assemblies, diagrams, data bindings, the save log and stored values. The only required database. |
| `x.db` | `x` | [Temp Database](TempDb) | Scratch/session state: variables, pasted data, MRU lists and other things that don't need to survive a "real" save. |
| `u.db` | `u` | [Universal Database](UniversalDb) | Reference data that's the same for everyone; today, units of measure and their conversions. |
| `y.db` | `y` | [Metaverse Database](MetaverseDb) | The metaverse schema and objects, plus the Silo's enums and syntaxes. |
| `w-<key>.db` | `w_<key>` | [World Database(s)](WorldDb) | One per World (connected data source): its schema, mappings into the Metaverse, and hand-authored tables for the built-in local world. Attached when needed. |

Each save adds a row to the Global database's `SaveLog`. Saved files that contain program files (`.dll`, `.exe`) are opened, but that code is never run; Silo warns about it.

*(planned)* **Encrypted Silos.** An encrypted Silo would keep a reduced, unencrypted [Stub Database](StubDb) in the outer file and the rest in an inner encrypted archive. This isn't implemented: an encrypted Silo can't be created or opened. (Secrets inside a Silo are encrypted; see [Global Database](GlobalDb).)

### See Also
* [Silo](Silo)
* [Connected Data](Data)
* [Connectors](Connectors)
