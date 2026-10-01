### Connected Data

**Connected Data** the concept of working with data locally with links back to its source, with mechanisms to watch, sync, and notify the user of notable events.

#### Data Shape
| Name | Shape | Tables | Columns | Rows | Names | Description
|--|--|--|--|--|--|--|
| Scalar | 1x1x1 | 1 | 1 | 1 | None | A single value
| Complex | 1x1x1 | 1 | 1 | 1 | None | A single complex value
| Object | 1x1x1 | 1 | 1 | 1 | None | A single value represening a serialized object
| Tuple | 1xNx1 | 1 | 2..* | 1 | Columns | Two or more disparate values 
| List | 1x1xN | 1 | 1 | 0..* | Column | Any number of items of the same type/column
| Table | 1xNxN | 1 | 1..* | 0..* | Table, Columns | Standard table (or view) 
| Result | 1xNxN | 1 | 0..* | 0..* | Columns | Result set from SRS query
| TableSet | NxNxN | 1..* | 1..* | 0..* | Tables, Columns | A set of multiple named tables. 
| ResultSet| NxNxN | 0..* | 0..* | 0..* | None | Results from an MRS query 
| Catalog  | NxNxN | 0..* | 1..* | 0..* | Tables, Columns | A SQL database, for example
| CatalogSet | NxNxNxN | 0..* x 0..* | 1..* | 0..* | Catalogs, Tables, Columns | A set of databses, such as a connected server

#### Data Scope
**Data Scope** refers to any parametric context provided to a parametric data source, such as a tabular function or a stored procedure.



#### Data Sources
Connectors expose data sources of varying types.  Each data source type serves a specific type of underlying data which can be accessed via a connector's connections.

| Connector | Data Source | Scope | Shape
|--|--|--|--|
| Process | Current Process | None | Object
| Process | Processes | None | List
| File | Directory | DirectoryScope | Tree 
| File | Content | None | Raw
| File | Decoded | FileScope | Unstructured
| File | Deserialized | FileScope | Structured
| Web | Method | WebScope | Structured 
| SQL | Query | SqlQueryScope | ResultSet
| SQL | Databases | None | CatalogSet
| SQL | Tables, Views | None | Table
| SQL | Functions | SqlFuncArgs | Table 
| SQL | Procedures | SqlProcArgs | ResultSet
| LDAP | RootDSE | None | CatalogSet
| LDAP | DefaultPartition | None | Tree
| LDAP | Branch | LdapContext | Tree
| Runtime | Assemblies | AppScope | List
| Runtime | Types | AssemblyScope | List
| Runtime | Properties | TypeScope | List

#### Data Typing
Columns in connected data must have an associated type that is one of:
* **String Syntax** - The data type on the storage side is (convertible to) a string and a [Syntax](Syntax) determines the format and any (de)serialization needed to arrive at an appropriate runtime value.
* **Static Type** - A static type such as *System.Version* or *int*
* **World Type** - A type (such as a table or view) defined in a connected system's *World*.
* **Meta Type** - A type or enum defined in the Silo's [Metaverse](Metaverse)
* **Complex Type** - A scalar value annoteted with measure or tag units, or a generic type implementation
* **Structural (Duck) Type** - A definition for a data structure based on its components
* **Dynamic** - raw JSON, XML, or YAML 

#### Schema
Silo can absorb the schema from the source system and cache it to speed up query creation and optimize local data storage.

| Data Provider | Data Set Schema | Field Schema | Action Schema | 
|-------------|--|--|--|
| **Shell**   | ComClass | ComProperty | ShellAction |
| **Web**     | WebCollection | WebField | WebMethod | 
| **Runtime** | Type | PropertyInfo | MethodInfo | 
| **SQL**     | SqlTable | SqlColumn | SqlProcedure | 
| **LDAP**    | LdapClass | LdapAttribute | LdapOperation |
| **Virtual** | DataSet | DataField | DataAction |


