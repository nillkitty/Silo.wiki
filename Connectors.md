# Connectors
> **Status: Partly implemented.** The built-in connectors listed under "Today" exist. The data-source mapping and the connector services table are the design and are mostly *(planned)*.

Connectors are top-level providers which give access, via [Connections](Connection), to the services Silo's features use. See [Connector](Connector) for the interface.

## Built-in Connectors (today)
| Connector | Reaches | Addresses | Notes |
|--|--|--|--|
| File | Local and UNC files and folders | `file:///C:/…`, `file://server/share/…` | Folders, files, drives; previews files and opens them in the default app |
| Registry | The Windows registry | `reg:`, `hklm:`, `hkcu:`, `hkcr:`, `hku:`, `hkcc:`, `hkpd:` | Keys and values |
| WMI | WMI on this computer or another | `wmi:///[namespace/]Class[/@]`, `wmi://server/…` | Namespaces, classes, instances, queries |
| LDAP | Active Directory and other LDAP servers, through ADSI | `ldap://`, `ldaps://`, `adsi://` | No host means the current domain |
| Web | HTTP(S) | `http://`, `https://` | Decides what to do from the response's `Content-Type` |
| Runtime | The running app: AppDomain → assemblies → types | | Connectionless |
| DI | The services registered in the component container | | Connectionless |
| URI | The URI namespaces Silo knows, as a tree | | Connectionless |
| LocalSilo | What the Silo itself holds: saved objects, secrets, preferences… | | Shown under each open Silo |
| Local | "This computer": the connection for things that have none of their own | | Made at startup |

**Not working yet:**
* **SQL Server**: `Connectors/Sql` has a `SqlConnection` and its tree nodes, but no SQL connector creates one, so it can't be added from the New Connection dialog.
* **Git, Host, NetInfo**: empty placeholder classes.
* **Process**: no Process connector exists.
* **SSH**: the `Connectors/Ssh` folder is empty.

## Data Sources by Connector *(planned)*
* File Connector
    * Directory (DirectoryScope) ▶ Tree
    * Content (None) ▶ Raw
    * Decoded (FileScope) ▶ Unstructured
    * Deserialized (FileScope) ▶ Structured
* Process Connector *(no such connector yet)*
    * Process   ▶ Object
    * Processes ▶ List
* Web Connector
    * Method (WebScope) ▶ Structured
* SQL Connector *(not wired up yet)*
    * Query (SqlQueryScope) ▶ ResultSet
    * Databases ▶ CatalogSet
    * Tables ▶ Table
    * Views  ▶ Table
    * Functions (SqlFuncArgs) ▶ Table
    * Procedures (SqlProcArgs) ▶ ResultSet
* LDAP Connector
    * RootDSE ▶ CatalogSet
    * DefaultNamingContext ▶ Tree
    * Branch (LdapContext) ▶ Tree
* Runtime Connector
    * () → AppDomain
    * AppDomain → Assembly list
    * Assembly → Type list

## Node Types by Connector

* File Connector
    * File System Root  `file:///`
    * Remote Server     `file://(hostport)/(share)`
    * Path              `file:///(path)`
    * Remote Path       `file://(hostport)/(share)/(path)`

## Connector Services
| Name | Service Type | Description | Status |
|--|--|--|--|
| Data Source | `IDataSource` | Defines a source of data | Exists (implemented by documents) |
| Discovery | `IDiscovery<Type>` | Defines a discovery mechanism for finding instances of a type | Exists |
| Preference | `IPreference` | Defines user-settable preferences | Exists |
| Syntax | `ISyntax` | Defines additional string syntaxes | Exists |
| Other Provider | `IProvider<Type>` | Provides some other type of commodity item | Exists |
| Schema | `ISchema` | Provides access to a data source's native schema | *(planned)* |
| Metadata | `IMetadata`, `IMetaProvider` | Provides metadata for use by other logic | *(planned)* |
| Action | `IDataAction` | Actions tied to data | *(planned)*; node commands today come from `ICommandProvider` and `IActionProvider<T>` |
| Event | `IEventSource` | Provides subscribable events | *(planned)* |
