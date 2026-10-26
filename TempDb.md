## Temp Database (`x.db`)
> **Status: Current** for the tables. Most are not used by the app yet; `Pasted` and `Stored` are.

The Temp database is scratch/session state — things that make working in a Silo convenient across a session but don't belong in the "real" saved data. It's meant to be pruned more aggressively than the other databases *(pruning is planned)*.

### Tables
| Table | Description |
|--|--|
| `Scalar` | A user variable (`Name`, `Type`, `Value`). |
| `Table` | A named table variable (`Name`). |
| `Function` | A named function variable (`Name`). |
| `Synonym` | A named alias pointing at a `Uri` `Target`. |
| `Pasted` | Data pasted in (`Source`, `Type`, raw `Data`). |
| `ReplStack` | Push/pop history of the current Data CLI location, as a `Uri`. |
| `OpenFile` | A file that was previously open (`FileUri`, `ProviderType`). |
| `OpenFileMru` | Most recently used open files (`FileUri`). |
| `VariableMru` | Most recently used variable names. |
| `AssemblyMru` | Most recently loaded assemblies (`AssemblyName`, `SourceUri`). |
| `ColorMru` | Most recently used colors (`Red`/`Green`/`Blue`/`Alpha`). |
| `TextMru` | Most recently used text snippets, grouped by `Kind`. |
| `PeopleMru` | Most recently referenced people (`PersonEid`). |
| `Stored` | Like the Global `Stored` table, but only remembered for the session: where the person was, as opposed to what the Silo keeps. |

Every table here descends from `TimedUserEntity`, so each row also carries the owning `User` and `Created`/`Modified` timestamps.

### See Also
* [Databases](Databases)
* [App](App)
