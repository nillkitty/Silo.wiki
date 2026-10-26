## Modes
> **Status: Partly implemented.** Two separate things exist today, described first. The mode table and the per-mode pane and menu lists further down are the design and are *(planned)*.

### Today
**User level** (*View → User Level*: **User**, **Author**, **Developer**, **Debug**) is a session-wide setting for how much of the app's own construction you can reach. Each level includes the ones below it:
* **User**: plain use. No design menus.
* **Author**: Ctrl+right-click opens the pink design menu for whatever is under the mouse (icon size, palette and pane options, draw.io pane restrictions, file settings…), and Ctrl+Shift shows what an item's right-click menu is built from. See [Debug Tools](DebugTools).
* **Developer**: also shows developer-level design items (how a piece of UI is built).
* **Debug**: also shows debug adorners and raw internal state.

**Silo access** is per Silo and per person. Each open Silo has a user context saying whether you can read, write, author or develop it, whether you own it, and whether it must open solo (`ISiloUserContext`). Authorizations are stored in the Silo (`Authorization` rows with a `SiloUserLevel`: Read, Write, Author, Develop; see [Global Database](GlobalDb)). Commands such as *New Connection* and *New Credential* are only enabled when you can author the active Silo.

These two are deliberately separate: the user level is a UI mode, Silo access is authorization. There is no separate *Edit* or *Read-Only* user level.

### Design *(planned)*

| Feature | R/O | U | A | D | Dbg| In Add'm To 
|---------|-----|---|---|---|----|-------------|
| Search  | Y   | Y | Y | Y | ---| DataSource & Search Type perms
| Query   | Y   | Y | Y | Y | -- | DataSource & Query/Dash Perms
| Config  | N   | N | Y | N | ---  
| Sync    | N   | N | Y | Y |
| Schema  | N   | Y | Y | Y |
| Updates | N
| 

### Read-Only Mode
When a Silo is read-only,
* Silo cannot be Saved
* *Save As* becomes *Make a Copy*
* No instances can be modified, created, ore deleted.
* Data movement is disabled
* Tasks are disabled
* Event Handlers are (mostly) disabled

Reasons a Silo is read-only:
* It was explictly opened read-only
* It is on write-protected media
* The user only has read access to the file/filesystem
* The Silo was created by a different user and Sharing is not enabled (but it's not encrypted)
* A Solo Silo was force-opened with other Silos open

### Edit Mode
Edit mode allows non-owner users to contribute, update, and "use" the Silo without being able to modify its structure or logic.  Edit mode is the default when the current user has Edit access to the Silo but not Author access.

### Author Mode
Author mode is the default for Silos you create or are owner of.  It allows you to add, edit, remove, and do most things,  with these exceptions:
* Developer and Debug related options are not displayed
* Actions which are not undoable are not permitted
* Actions which modify the schema, delete data, or write changes to external systems require a per-instance confirmation, sometimes more.
* You can switch down to Edit or Read-Only mode to test the Silo in the context of someone you're considering sharing it to.  See Sharing

* Panes
    * Data
    * Sockets
    * Status
    * Job Controller
    * Errors & Warnings
    * Sharing
    * Policy
    * Metaverse Designer
* Context Menu Items
    * Security...   
    * Share...
    * Properties

### Developer Mode
Developer mode is not the default because it displays too many things and is either only useful to people highly famliar with everything in Author mode, or to be used sparingly for troubleshooting.

Developer mode extends Author Mode by adding:
* Panes
    * Terminal
    * Log
    * Event Dispatch
    * Logic
        * DLL
            * Loaded Non-MS Assemblies
        * PS
            * Modules
                * Imported
                    * Cmdlets
                    * Types
                * Available
                * Silo Cmdlets
                * External Cmdlets
            * Files
        * SQL
            * Procedures
            * Functions
            * Triggers

    * Resources
        * App Container
        * Silo Container
        * Connection Container
    * Platform
        * Environment
        * EventLog
        * FileIO
        * ODBC
        * Kernel
        * Objects
        * PerfCounters
        * PowerShell
        * Registry   
        * RSOP
        * Shell
        * WID
        * WMI
        * 
    * Structure
        * Composite SIlo File [bundle.silo]
            * Z.db [4096 bytes]
                * Unencrypted Header
            * Encrypted Silo [_bundle.silo]
                * Z.db [948.38 MB]
                * X.db
                * U.db
* Context Menu Items
    * Developer
        * Get URI
        * Dump
        * Inspect
* Status Bar Sections
    * Debug
    * Assemblies
### Debug Mode
Debug mode adds even more verbose options, menu items, and panes, but it also reveals adorners on most items that provide verbose low level details,

* **Adorners**
* **Panes**
    * **Watch**
    * **Containers**
* **Menus**
    * View
        * Show system tables
        * Show internal events
        * Show debug info in History
        * Show current values
        * Show UI types
        * Throw Exceptions to Toasts
    * **Debug**
        * **Invoke Debugger** - Opens the registered debugger
        * **Break Debugger** - Breaks into an attached debugger
        * **Resolve Service...** - Resolves a service for a specified interface or class name.
        * **Parse URI...** - Parses an input URI and describes its hypothetical execution without running it
        * **Run Action...** - Runs a named action by specifying a name or selecting one from a list
        * **Tracing** - Enable tracing on
            * App Tracing
            * Databasd
            * Serializer
            * WPF
            * Serilog
            * Entity Framework
            * Events
            * Window Messages
            * Disk
            * PowerShell
            * FileSystem
            * Registry      
        
* Context Menu Items
    * **Watch** - Adds the target item to the Watch pane 
    * **Assign Name** - Assigns a variable name to the target item and focuses the Terminal pane
