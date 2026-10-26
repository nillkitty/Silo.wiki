### Silos
> **Status: Current.**

**Silo** is also the name for a Silo (application) document.
A Silo is a file holding a set of SQLite databases (one SQLite file, or a zip of several; see [Databases](Databases)) that stores the user's preferences, connections, metadata, diagrams, tables, syntaxes and enums, stored values, secrets, and (as those features arrive) cached and synced data.

A Silo can be opened from a file or from a URL (`https://`, or a git repository); a Silo opened from a URL is cached locally and every save is sent back. A **Solo** Silo opens in its own process (`Silo.exe /P <file>`). Several Silos can be open at once; one is the *active* Silo.

#### Silo Features
* [Navigation](Navigation)
* [Connector Services](Connectors)
* [Connected Data](Data)
* [Databases](Databases)
* [Labs](Labs)
* [Metaverse / Inbound Sync](Metaverse) *(planned)*
* Outbound Sync *(planned, no page yet)*
* Units of Measure and Tag Units *(planned, no page yet)*; see [Universal Database](UniversalDb)
* Data Syntax: the Syntax Lab and **Schema → Data Handling → Syntaxes** *(no page yet)*
* Multi-User *(planned, no page yet)*; see `Authorization` in [Global Database](GlobalDb)
* Logging: *Silo → Export/Backup → Logs* *(no page yet)*
* Notifications *(planned, no page yet)*
* Backup and Auto-Backup *(planned, no page yet)*; *Silo → Export/Backup* exists
