# Connected Data
> **Status: Partly implemented.** The data shapes and kinds the code uses today are in "In the code today" below. The shape table, data scopes, data typing list and schema absorption are the design and are *(planned)*.

**Connected Data** the concept of working with data locally with links back to its source, with mechanisms to watch, sync, and notify the user of notable events.

## Concepts
### In the code today
Every type Silo works with (`IType`, in `Contracts/Providers/Data/Shape/IType.cs`) has a **DataShape** and a **DataKind**:

| DataShape | Shape | Meaning |
|--|--|--|
| Unknown | | Not known |
| Dynamic | | Changes from value to value |
| Scalar | 1x1x1 | A single value |
| Columnar | 1xNx1 | A tuple/struct, or one row of a table |
| Linear | 1x1xN | An array or list |
| Tabular | 1xNxN | A table: many rows of the same columns |
| Multitabular | NxNxN | A data set of one or more tables |
| Object | | An object with key/value properties |
| Container | | Objects that contain other objects (enumerable) |

| DataKind | Meaning |
|--|--|
| Open | Has unbound type arguments |
| Nominal | Typed by name |
| Dynamic | Not typed |
| Syntax | A string plus a Syntax that converts it to and from an object |
| Structural | Typed by structure (duck typing) |

Saved objects in a Silo are grouped in the Explorer by these shapes (Linear, Columnar, Tabular…).

### Data Shape *(planned design)*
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

### Data Scope *(planned)*
**Data Scope** refers to any parametric context provided to a parametric data source, such as a tabular function or a stored procedure.


## Architecture
### Data Sources
Connectors expose data sources of varying types.  Each data source type serves a specific type of underlying data which can be accessed via a connector's connections.


### Data Typing *(partly implemented: see DataKind above)*
Columns in connected data must have an associated type that is one of:
* **String Syntax** - The data type on the storage side is (convertible to) a string and a Syntax determines the format and any (de)serialization needed to arrive at an appropriate runtime value.
* **Static Type** - A static type such as *System.Version* or *int*
* **World Type** - A type (such as a table or view) defined in a connected system's *World*.
* **Meta Type** - A type or enum defined in the Silo's [Metaverse](Metaverse)
* **Complex Type** - A scalar value annoteted with measure or tag units, or a generic type implementation
* **Structural (Duck) Type** - A definition for a data structure based on its components
* **Dynamic** - raw JSON, XML, or YAML 

### Schema *(planned)*
Silo is meant to absorb the schema from the source system and cache it to speed up query creation and optimize local data storage.

| Data Provider | Data Set Schema | Field Schema | Action Schema | 
|-------------|--|--|--|
| **Shell**   | ComClass | ComProperty | ShellAction |
| **Web**     | WebCollection | WebField | WebMethod | 
| **Runtime** | Type | PropertyInfo | MethodInfo | 
| **SQL**     | SqlTable | SqlColumn | SqlProcedure | 
| **LDAP**    | LdapClass | LdapAttribute | LdapOperation |
| **Virtual** | DataSet | DataField | DataAction |


