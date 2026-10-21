# Connectors
Connectors are top-level providers which provide access via [Connections](Connections) to a number of services used by Silo's features.

## Built-in Connectors

### Data Sources by Connector
* File Connector
    * Directory (DirectoryScope) ▶ Tree
    * Content (None) ▶ Raw
    * Decoded (FileScope) ▶ Unstructured
    * Deserialized (FileScope) ▶ Structured
* Process Connector
    * Process   ▶ Object
    * Processes ▶ List
* Web Connector
    * Method (WebScope) ▶ Structured
* SQL Connector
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

| LDAP | RootDSE | None | CatalogSet
| LDAP | DefaultPartition | None | Tree
| LDAP | Branch | LdapContext | Tree
| Runtime | Assemblies | AppScope | List
| Runtime | Types | AssemblyScope | List
| Runtime | Properties | TypeScope | List

## Connector Services
|  Name | Service Type | Description |
|--|--|--|
| Data Source | `IDataSource` | Defines a source of data
| Discovery | `IDiscovery<Type>` | Defines a discovery mechanism for finding instances of s type
| Preference | `IPreference` | Defines user-settable preferences
| Syntax | `ISyntax` | Defines additional string syntaxes
| Schema | `ISchema` | Provides access to a data source's native schema
| Metadata | `IMetadata`, `IMetaProvider` | Provides metadata for use by other logic
| Action | `IDataAction` | Actions tied to data 
| Event | `IEventSource` | Provides subscribable events
| Other Provider | `IProvider<Type>` | Provides some other type of commodity item.