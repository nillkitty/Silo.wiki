
# XQL
XQL is a multiparadigm query language developed to address shortcomings with the syntax for SQL.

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
``` sql
-- Equivalent SQL:  SELECT * FROM [silo].[Diagrams]
[silo:Diagrams]
```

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
### Comprisons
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


### Projection
``` sql
-- Projection
[local:ProjectPeople] <= 
    clr:System.Diagnostics.Process::GetProcesses()
```

### Insertion
``` sql
-- Insertion
[local:DeviceTypes] <- 
    { Name: TESTDEVICE2, Serial: MXU28C9F1C }
```

### Transclusion
``` sql
-- Transclusion
[local:DeviceTypes] <- 
    [silo:Stored/String]
        where:     { exists: Serial }
        keep:      [ Name, Serial ]
```

### Transformation
``` sql
-- Transformation
[local:DeviceTypes]
    where:  { field: Serial,
              or: { contains: ' ', contains: '\t' }}
    update:
            { Serial: { trim: Serial }}
```

### Aggregation
``` sql
-- Aggregation
let d=[local:DeviceType]
let p=[local:ProjectPeople]
let d->Owner :: p.Email
d=>Owner
    where:  
        and:    { p.status: 'Active' },
                { d.status: 'Assigned' }
```

### Subqueries
``` sql
-- Subqueries
$h = [local:Device]
$p = [local:ProjectPeople]
$p->Hardware := h.Owner :: p.Email

select:
    p.Email + { 
        NumTotal: p->Hardware.Count,
        NumAssigned: p->Hardware
            where: { Status: 'Assigned' },
        MostRecentSeen: { max: p->Hardware.LastSeen }
    } 
    where: { NumAssigned: 0 }

```