# Types
> **Status: Partly implemented.** The type provider table below shows what exists today. Type naming, open (generic) types, the core aliases, structural typing and conversions are the design and are *(planned)* unless marked otherwise.
Silo supports three kinds of types, interchangably:
1. Nominal (named) typing
1. Structural (duck) typing
1. No typing (dynamic data)
## Dynamic Typing
Dynamic typing is the easiest to cover.   Data which is dynamic in nature has no type information other than the context from which it was obtained.
### Equality
* Runtime data with no type information is compared using recursive structural equality (DeepEquals)
### Runtime
* Silo uses `object` (`System.Object`) at runtime for instances of an indeterminate type.
* Silo will attempt to convert structured string data into a `JToken`, whether a scalar value, a `JArray`, or a `JObject`;  data deserialized from YAML is converted to JSON first.  HTML, XAML, and XML are loaded as modified  `XElement` trees.
### Storage
Silo's default data type for dynamic storage is the unbounded, immutable `string` (`System.String`), from which data can be cast, converted, parsed, deserialized, etc.
## Nominal Typing
**Nominal Typing** involves tracking an absolute *Type* for each article of data.  A **Type** defines a number of characteristics:

* The [Shape](Data) of the data
* Inheritance / Base Type
* Display Details
* Storage Details
* Validation Details
* Valid [Properties and Fields](Properties) (aka attributes, columns)
* Relational Navigation
* Methods / Actions


### Type Providers
*Types* are provided by **Type Providers**

| Type Provider | Prefix | Description | Today |
|--|--|--|--|
| **RuntimeTypeProvider** | `clr:` | provides the underlying .NET types as a fallback | Works |
| **DynamicTypeProvider** | `dyn:` | types for dynamic (untyped) data | Works |
| **SyntaxTypeProvider** | `syntax:` | lets you use the Silo's Syntaxes (**Schema → Data Handling → Syntaxes**) as types | Works (looks up the active Silo's syntaxes by name or alias) |
| **EnumTypeProvider** | `enum:` | lets you use the Enums defined in the Silo | Works |
| **WorldTypeProvider** | &lt;*WorldPrefix*> | provides types of data in connected Worlds (e.g. SQL types, LDAP classes, XML schemas) | Stub: knows no types yet |
| **MetaverseTypeProvider** | `mv:` or `meta:` *(planned)* | provides your golden set of working types (see [Metaverse](Metaverse)) | Stub: knows no types yet |
| **PersonaTypeProvider** | `my:` *(planned)* | lets you create ad-hoc types for things | Stub: knows no types yet |
| **UnitTypeProvider** | `mv-unit:` *(planned)* | lets you use Units on compatible values | Stub: knows no types yet |
| Or add your own! | | Just implement *ITypeProvider* | |

The prefixes `syntax:` and `enum:` replace the `mv-syntax:` and `mv-enum:` of earlier drafts.

### Open Types *(planned)*
Open types, or unbound Generic types, are types that require or more arguments to use;  you
supply the arguments (other non-open Types) and a specialized type is constructed for that use.

Here are the most commonly used:

| Open Type | Argument(s) | Description | Example
|--|--|--|--|
| Array | TElement | An array of items, contiguious in memory | `int Array`<br />`int[]`<br />`Array<int>`
| List  | TItem | A mutable/working list of items | `YamlDocument List`<br />`List<YamlDocument>`
| Map   | TKey, TValue  | A key-value association/hashtable | `Map<int<orderNum>, Order>`
| Span | TElement | A view into values already in memory. | `Span<byte>`<br />`byte Span`
| Grouping | TKey, TItem | A set of items grouped by a property value | `Grouping<string, Person>`

### Type Naming *(planned)*

```
[<prefix> ':']                                      # optional provider prefix
    [... [<namespace> '.']]                         # optional qualifying namespace
    <type-name>                                     # type name
    ['<' <type-arg> [',' <type-arg> ...]  '>']      # type args if needed
    ["[]"]                                          # optional array specifier
    [<space> <suffix-name> ...]                     # suffixes

```
* If a prefix is defined (e.g. `clr:System.DateTime`) it determines the type provider which will resolve the remainder of the type name.
* A qualifying namespace can be supplied:
```
Students
dbo.Students
AR.dbo.Students
clr:System.Version
clr:global::System.Version
```
* Generic arguments can be supplied between angle brackets, separated with commas;  or as a suffix if there is only one:
```
List<string>                        # as usual
Dictionary<string, DateTime>        # two args
List<meta:MetaverseEmployee>        # qualifying provider
string List                         # F# style
wmi:NetworkAdapter seq              # way nicer
clr:System.Collections.Generic.List<clr:System.Version> # very precise
Dictionary<imdb:PersonId, my:FanFiction List>    # mixed syntaxes
```
These represent the same type:
```
Guid[], Array<Guid>, Guid array
```


### Core Types and Aliases *(planned)*
Not implemented as type names yet. (Several of the short names, such as `guid` and `jobj`, exist as the keys of Silo's built-in *syntax parsers*.)


| Silo Type Name | Other Aliases | Definition | 
|--|--|--|
| `obj` | object | clr:System.Object |
| `byte` | uint8 | clr:System.Byte |
| `int8`  | sbyte    | clr:System.SByte
| `int16` | short | clr:System.Int16 |
| `int32` | int | clr:System.Int32 |
| `int64` | long | clr:System.Int64 |
| `uint16` | ushort | clr:System.UInt16 |
| `uint32` | uint | clr:System.UInt32 |
| `uint64` | ulong | clr:System.UInt64 |
| `nint` | intptr | clr:System.IntPtr |
| `string` | str | clr:System.String |
| `date` |  | clr:System.Date |
| `datetime` | when | clr:System.DateTime |
| `timespan` | tspan | clr:System.TimeSpan |
| `dto` | whenz | clr:System.DateTimeOffset |
| `tz` | timezone | clr:System.TimeZone |
| `guid` | uniqueidentifier | clr:System.Guid |
| `hid` | hierarchyid | clr:SqlTypes.HierarchyId |
| `jobj` | jobject | clr:Newtonsoft.Json.Linq.JObject |
| `jtok` | jtoken | clr:Newtonsoft.Json.Linq.JToken |
| `jarr` | jarray | clr:Newtonsoft.Json.Linq.JArray |
| `xele` | xelement | clr:System.Xml.Linq.XElement |
| `xatt` | xattribute | clr:System.Xml.Linq.XAttribute |
| `xdoc` | xdocument | clr:System.Xml.Linq.XDocument |

## Structural/Duck Typing *(planned)*

Structural typing works through a number of parameters that are determined
by the configuration of the Source from which data is obtained.

| Parameter | Description | Default
|--|--|--|
| Equality Provider | Determines how values are compared for equality (`== !=`) | StructuralEqualityProvider 
| Comparison Provider | Determines if/how values can be compared (`> >= < <=`) | StructuralComparisonProvider
| Type Display Provider | Determines how the type of the data is displayed | StructuralTypeNameProvider
| Instance Display Provider | Determines how values of the data are displayed | StructuralDataDisplay
| Storage Provider | Determines how to serialize/encode the values (to a string) | StructuralStorage

## Type Conversion *(planned)*
Type conversion can occur a number of ways:
1. Implicit or Explicit conversion exists at the CLR level (on either type)
1. Registered ValueConverter types for a piece of data's nominal type (in either direction)
1. User-defined Conversion 
1. Built-in Conversions
