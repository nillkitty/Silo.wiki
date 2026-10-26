
# XQL
> **Status: Planned.** XQL is a design; there is no XQL parser or engine in the code yet.

XQL is a multiparadigm query language developed to address shortcomings with the syntax for SQL.

The information on this page pretains to the query language aspect -- the XQL equivalents of common SQL operations.  
See [Scripting](Scripting) for more ways XQL can be used. 

### Framing
#### Basic Queries
A **basic query** is a single query inside a single batch, inside a command message.

``` haskell
-- Return the table of diagrams in the Silo
[silo:Diagrams]
```

#### Multiple Queries per Batch
Multiple queries per batch is accomplished by either using the `;` operator.  The `;` operator separates queries in the same batch (and thus same set of result sets):
``` haskell
-- This returns the Diagrams table and Users table
-- (as separate result sets) in a single operation
[silo:Diagrams];[silo:Users]
```

#### Multiple Batches per Command
If you need to stage operations into batches (in SQL this is done with the `GO` statement) you can use the `;;` operator:
``` haskell
-- Equivalent to SQL:
--   SELECT * FROM Diagrams;
--   GO;
--   SELECT * FROM Users
[silo:Diagrams];;
[silo:Users]
```

### Selection
The last value in a batch is implicitly the return value.  Merely stating a data source, literal, or expression will return its evaluated value as the return set.

#### Selecting tabular data

##### Selecting from a table
``` haskell
-- Equivalent SQL:  SELECT * FROM [silo].[Diagrams]
[silo:Diagrams]
```
##### Constructing a literal table
``` haskell
#table(
    10, 20
    15, 40
    20, 60
    25, 80
) 
```
results:
| [0] | [1] |
|-----|-----|
| 10 | 20 
| 15 | 40
| 20 | 60
| 25 | 80 |

With literal schema;

``` haskell
#table(
    <schema=Id,Value>
    10, 20
    15, 40
    20, 60
    25, 80
) 
```
results:
| Id | Value |
|-----|-----|
| 10 | 20 
| 15 | 40
| 20 | 60
| 25 | 80 |


#### Selecting columnar data

``` haskell
[db:Table].First
```
or
``` haskell
[db:Table<1>]
```
returns
| Id | Value | 
|----|-------|
| 0  | abc   |


#### Selecting scalar values

``` haskell
[db:Table].First.Value
```
or
``` haskell
[db:Table<1>].Value
```
or
``` haskell
[db:Table].Value<1>
```
returns
| Value |
|-------|
| abc   |


#### Selecting linear data

``` haskell
[db:Table].Value
```
returns
| Value |
|-------|
| abc   |
| def   |
| ghi   |


#### Selection by Key
Selecting a single row based on its primary key has a special
syntax in XQL:
``` sql
-- Equivalent SQL:  
--      SELECT * FROM [silo].[Diagrams] 
--      WHERE Id = 4
[silo:Diagrams 4]
```
If for some reason the data source name has spaces:
``` haskell
[local:'Diagram File' 4]
```
These are equivalent to:
``` haskell
[silo:Diagrams]($$key==4)
```
`$$key` is a system variable representing the current row's primary key.

#### Limiting Result Size

Size limits can be imposed by supplying a constraint on the output results in 1, 2, or 3 dimensions.:
```
'[' <full-dsrc-name> '<' [<tab-range> ',']
                     <row-range> 
                     [',' <col-range>] '>' ']'
```

| XQL | Meaning |
|-----|---------|
| `[silo:x<2>]` | Limit to 2 rows
| `[silo:x<1,200>]` | Limit to 1 table with 200 rows
| `[silo:x<5,1000>]` | Limit to 5 tables each with 1K rows
| `[silo:x<1,100,5>]` | Limit to 1 table, 100 rows, first 5 columns

#### Advanced Ranging

The synatax of each element of the `[tab,]row[,col]` tuple is:
```
range-arg       := [{ <index>
                   | <range> }]

range           := <index> [".." [<index>]]
index           := ['^'] ['-'] <unsigned-value>
```
A `^` prefix means "from the end" (e.g. `^1` is the penultimate)
A `-` prefix indicates the set of rows should be reversed.

| XQL | Meaning |
|-----|---------|
| `[silo:x<40..60>]` | Skips 40 rows, then selects the next 20 rows
| `[silo:x<..^5>]` | Selects all rows except the last 5
| `[silo:x<1..^1>]` | Leaves off the last table, but requires at least one.  If only one table is in the result, it is returned as-is.
| `[silo:x<..^5>]` | Selects all rows except the last 5
| `[silo:x<-100>]` | Selects the first 100 rows, in reverse order (100, 99, 98...)
| `[silo:x<..-100>]` | Selects the last 100 rows and reverses them (^100, ^99, ^98)


##### Limiting Rowcount
``` sql
-- Equivalent SQL:  
--      SELECT TOP 100 * FROM [silo].[x]
[silo:x<100>]
```


#### Filtering
To filter in XQL, use `[data:source](criteria...)`
``` sql
-- Equivalent SQL:  
--      SELECT * FROM [silo].[Diagrams] 
--      WHERE Name = 'Test Diagram'
[silo:Diagrams](Name == "Test Diagram")
```
### Comparisons
| Comparison | Case Sensitive | Culture Sensitive | Description
|--|--|--|--|
| **Value Is [Not]** | False | False | Text equality 
| **Value Is [Not] Exactly** | True | True | Binary equality
| **Value Loosely Matches** | False | False | Wildcard ("LIKE") Match
| **Value Strictly Matches** | Configurable[^*] | Configurable[^*] | Regular Expression Match
| **Value [Not] In (List)** | False | False | Text comprison against elements of a list
| **Value [Not] Exactly In (List)** | True | True | Binary comprison against elements of a list

[^*]:  Regex match has configurable case (`i`) and culture (`u`) sensitivity via *Regex Flags*

### Comparison Operators
| Operator | Syntax | Description | Truthy Example
|--|--|--|--|
| `==` | `a == b` | Value Is | `"bird" == "BiRd"`
| `!=` | `a != b` | Value Is Not | `"cat" != "dog"`
| `~=` | `a ~= b` |  Value Loosely Matches | `"Piscataway" ~= "*cat*"`
| `===` | `a === b` | Value Is Exactly | `"panda" === "panda"`
| `!==` | `a !== b` | Value Is Not Exactly | `"snake" !== "sNaKe"`
| `~==` | `a ~== b` | Value Strictly Matches | `"Hoboken" ~== "^\s{7}$"`
| `in` | `a in list` | Value In List | `"a" in CHARS("BAD")`
| `not in` | `a not in list` | Value Not In List | `"a" not in ["z"]` 
| `ein` | `a ein list` | Value Exactly In List | `"bar" in ["foo","bar","baz"]`
| `not ein` | `a not ein list` | Value Not Exactly In List | `"j" not ein []` 


### Short vs Long Syntax
| Syntax | Short Syntax | Long Syntax |
|--------|--------------|-------------|
| where  | **source**(*predicate*) | **source**<br />&nbsp; &nbsp; &nbsp; where: { *predicate* }
| select | **source**.*column name*<br />**source**[*column names*] | **source**<br />&nbsp; &nbsp; keep: { *column names* } <br /> &nbsp; &nbsp; select: { *column names* } 
| insert | **source** `<-` *rows* | **source**<br />&nbsp; &nbsp; insert { *rows* }
| update | **source** `<<` *row transforms* | **source**<br />&nbsp; &nbsp; update { *row transforms* }
| select into | **new source** `<=` *rows* | **source**<br />&nbsp; &nbsp; create { *rows* }

### Projection (select .. into .. from ..)
The `<=` operator is used to project data to a new data source (e.g. new table), pursuant to user permissions.

``` haskell
-- Projection 
-- SQL equivalent:  SELECT * INTO [local].[ProjectPeople] 
--                    FROM 
[local:ProjectPeople] <=  [silo:Diagrams]([Name] like "Contact*")
```

### Insertion (insert .. values)
The `<-` operator is used to insert data into a data source;  the data being inserted must be a compatible data shape.

``` haskell
-- Insertion
-- SQL equivalent:  INSERT INTO [local].[DeviceTypes]  
--                      (Name, Serial) VALUES ('TESTDEVICE2',
--                          'MXU28C9F1C') 
[local:DeviceTypes] <- 
    { Name: TESTDEVICE2, Serial: MXU28C9F1C }
```

### Transclusion (insert .. select .. from ..)
The `<-` operator can also be used to insert multiple rows from a tabular (or compatible) source.
``` haskell
-- Transclusion
-- SQL equivalent:  INSERT INTO [local].[DeviceTypes]
--                      SELECT Name, Serial FROM [silo].[Stored].[String]
--                      WHERE Serial IS NOT NULL
[local:DeviceTypes] <- 
    [silo:Stored/String]
        where:     { exists: Serial }
        keep:      [ Name, Serial ]
```

### Transformation (update)

``` haskell
-- Transformation
-- SQL equivalent:  UPDATE [local].[DeviceTypes]
--                      SET Serial = TRIM(Serial)
--                      WHERE Serial LIKE '% %' OR Serial 
--                          LIKE CONCAT('%', CHAR(9), '%')
[local:DeviceTypes]
    where:  { field: Serial,
              or: { contains: ' ', contains: '\t' }}
    update:
            { Serial: { trim: Serial }}
```

### Aggregation
``` haskell
-- Aggregation
-- SQL equivalent:      SELECT *
--                      FROM [local].[DeviceType] AS [d]
--                      JOIN [local].[ProjectPeople] AS [p]
--                        ON [d].[Owner] = [p].[Email]
--                      WHERE [p].Status = 'Active'
--                        AND [d].status = 'Assigned'
let d=[local:DeviceType]
let p=[local:ProjectPeople]
let d->Owner :: p.Email

d=>Owner
    where:  
        and:    { p.status: 'Active' },
                { d.status: 'Assigned' }

--OR
d=>Owner(p.status=='Active' && d.status='Assigned')
```

### Subqueries
``` haskell
-- Subqueries
-- SQL equivilant:        
--    SELECT * FROM
--        (SELECT Email from ProjectPeople) e
--    CROSS APPLY
--        (SELECT COUNT(*) NumTotal,
--                COUNT(CASE WHEN h.Status = 4 THEN 1 END) NumAssigned,
--                MAX(h.LastSeen) MostRecentSeen
--                FROM Devices h
--                WHERE Owner = e.Email) hw
--    WHERE hw.NumTotal > 0

-- Alias inner table
$h = [local:Device]
-- Alias outer table
$p = [local:ProjectPeople]
-- Create relation  'Hardware' between 
--      Device.Owner equals ProjectPeople.Email
$p->Hardware := h.Owner :: p.Email
    select:
        { 
            ProjectPeople.Email,
            p.Email + { 
                NumTotal: p->Hardware.Count,
                NumAssigned: p->Hardware
                    where: { Status: 'Assigned' },
                MostRecentSeen: { max: p->Hardware.LastSeen }
            } 
        }
    where: { NumAssigned: 0 }

```
### Variables

| Variable Type | Example                 | SQL Equivalent                                                                                           |
| ------------- | ----------------------- | -------------------------------------------------------------------------------------------------------- |
| Scalar        | `$x = 5`                | `DECLARE @x int = 5`                                                                                     |
| Linear        | `$x = 0..101`           | `DECLARE @x TABLE (x int)` <br />`INSERT @x VALUES ((0)),((1)),((2)).`...                                |
| Tuple         | `$x = (4, 'Bananas')`   | `DECLARE @x TABLE (x int, y nvarchar(max))`<br />`INSERT @x VALUES (4, 'Bananas')`                       |
| Tabular       | `$x = [Table]`          | `DECLARE @x TABLE (id int, val nvarchar(max))`<br />`INSERT @x SELECT * FROM Table`                      |
| Multitabular  | `$x = [Table],[Table2]` | `DECLARE @x nvarchar(max) = (`<br />`      SELECT`<br />`         (SELECT * FROM Table1 FOR JSON AUTO) AS [Table1],`<br />`        (SELECT * FROM Table2 FOR JSON AUTO) AS [Table2]`<br />`   FOR JSON PATH)` |
| System        | `$$key`                 | `SCOPE_IDENTITY()`


### Arity Conversion

| From     | To       | Conversions |
| -------- | -------- | ----------- |
| Scalar   | Row      | `ROW(4,5)` |
| Row      | Table    | `ROWS($r1, $r2)`  |
| Table    | Data Set | `SET($table)` |
| Data Set | Table    | `$dset[0]`<br />`$dset['Table name']`<br />`TABLE($dset, 0)` |
| Table    | Row      | `$table[20]` (get row 20)<br />`$table<1>` (limit 1 row)<br />`ROW($table, 20)` |
| Row      | Scalar   | `$row[0]`<br />`$row['Column Name']`<br />`CELL($row, 0)` |
| Scalar   | Array    | `[$x, $y, $z]`<br />`ARRAY(1, 2, 3)`<br />`(1,2,3) as jarr`<br />`#array(0..20)` |
| Scalar   | Object   | `@{ size: $s, name: $n }`<br />`#jobj(size: $s, name: $n)` |
| Scalar   | Tree     | `NODE(4)`<br />`#tree($i)` |


### Functions
#### ARITY(X)
ARITY(x: *any*)
Returns the arity of the input value:  
| Value Type | Return Value |
|------------|--------------|
| Empty      | 0
| Scalar     | 1
| Columnar   | 2
| Linear     | 3
| Tabular    | 4
| Multitabular | 5 

#### SHAPE(x)
SHAPE(x: *any*) 
Returns the data shape of the input value.  Same as `TABLES(x),ROWS(x),COLS(x)`
| Value Type   | Return Value |
| ------------ | ------------ |
| Empty        | `0,0,0`             |
| Scalar       | `1,1,1`      |
| Columnar     | `1,1,N`      |
| Linear       | `1,N,1`      |
| Tabular      | `1,N,N`      |
| Multitabular | `N,N,N`      |

### TABLES(x)
TABLES(x: *any*)
Returns the number of tables in the input value

### ROWS(x)
ROWS(x: *any*)
Returns the number of rows in the input value

### COLS(x)
COLS(x: *any*)
Returns the number of columns in the input value

### SIZE(x)
SIZE(x: *any*)
Returns the total number of cells (tables * rows * columns) in the input value

### SIZEOF(x)
SIZE(x: *any*)
Returns the total number of bytes occupied by the input value

### TYPEOF(x)
TYPEOF(x: *any*)
Returns the simplified, canonical type of the input value

