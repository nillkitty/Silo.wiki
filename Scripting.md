# Scripting
Scripting is exposed through the following contexts:
* Scripts stored in the Silo which are explicitly marked Executable
* Scripts entered directly in the terminal
* Scripts embedded in queries entered into a query window

Scripts can be invoked through a number of means:
* Manually in the terminal
* Manually in a query
* Scheduled via a Task
* Wired to Silo events, such as Sync jobs, or post-save events

## Embedding in Queries
XQL:
``` haskell
[#js(
    var x = [1, 'banana'];
    var y = [10, 'strawberry'];
    var schema = new Schema([{type: 'int', name: 'qty'}, 
                             {type: 'string': name: 'product'}]);
    return new Table(schema, [x, y]);
)]
```

SQL:
``` sql
    SELECT * FROM OPENQUERY([JS], 'return new Table([1,2,3])')
```

## Queries in Scripts
JS:
``` js
    var z = query.sql('select * from kittens');
    var x = query.xql('[kittens]');
    console.info(z, "SQL");
    console.info(x, "XQL");
```
F#:
``` fsharp
    "Select * from kittens" |> query.sql |> console.info "Result(SQL)"
    "[kittens]" |> query.xql > console.info "Result(XQL)"
```