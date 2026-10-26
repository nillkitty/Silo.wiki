# Metaverse
> **Status: Planned.** The Metaverse tables exist (see [Metaverse Database](MetaverseDb)), but nothing syncs World data into them yet: no joins, projections, provisioning, pending changes or history. This page is the design.

The **Metaverse** (no, not the Mark Zuckerberg one) is a metadirectory term for the set of objects which represent the aggregate logical view across all data mapped for such use, including data computed from multiple sources, data generated based on imported data, and virtual data.

The metaverse represents the ideal logical structure of the items you're working with, had they all been in a single data source under your control.

## As a Data Source
Working with metaverse objects has a few tradeoffs
1. Data is always typed the way you want, with attributes named the way you want them, with values in the format that's most usable to you.
1. Data is always available, albeit out-of-date;  data in the Metaverse is always stored in your Silo with the latest known values.
1. You should run at minimum a *Delta Import* and *Delta Sync* to ensure the Metaverse is up-to-date before using its data

If you work with individual Metaverse objects routinely, you can enable **Auto-Sync** in the [World Mapping](WorldDb) for a given type to enable Silo to import and sync individual objects you're working with on-the-fly.

## Composition
The **metaverse schema** is made up of:
* **Metaverse Types** (or *Meta types*, or *MV Types* for short) define the types of objects in the Metaverse
* **Metaverse Attributes** (*MV Attributes*) define the properties of each type
* **Enums** define tables of defined values for attributes with an enumerable set of valid values.  See Enums
* **Units** define tags which annotate values of an attribute for units-of-measure or classification.  See Units

The **metaverse content** is made up of:
* **Metaverse Objects** which each have a *metaverse type* dictating their structure and attributes, as well as their unique primary key.  MV objects in turn have:
    * One or more **Object Connectors** that represent links to the source objects that contribute data.   These track per-object sync and import status, and --if enabled -- the following objects which handle Exports/modification of the Data Source:
        * An optional **Pending Create** object which corresponds to an object not yet created in the connected source.
        * An optional **Pending Delete** object corresponding to connectors that logic is deprovisioning (deleting the source data)
        * An optional **Pending Remame** object for connectors which are being renamed/moved by logic
        * Any number of **Pending Update** objects, corresponding to attribute updates in which data is synchronizing outbound from the Metaverse to the connected source.    
    * Any number of **History** objects detailing changes made to the metaverse object and/or its attributes, based on the level of value tracking that's configured.
    * Any number of **Tag** objects configured by the user, allowing objects to be selected in bulk like a CSS class
    * Any number of **Alias** objects representing aliases/variables created by the user

## Type Relation
The Metaverse supports two types of *type relation*:
1. **Inheritance** - A more specific type can *inherit* a base type to extend it, optionally shadowing attributes defined in the base type.  (e.g. *Employee* inherits *Person*)
2. **Extension** - Any type can *include* one or more *auxiliary types* which merely append additional attributes defined in a common functional type.  (e.g. *Person* includes *ContactFields*)

### Type Compatibility
When an instance of type *T* is expected, the set of compatible types includes:
* instances of *T*
* instances of types inheriting *T*
* instances of types including *T*
* base types of *T* marked as *Contravariant*

## Instance Relation
Silo supports these types of instance relation:
* **Hierarchical** - If an MV *reference* attribute has the **Parent** or **Children** role, it creates a hierarchial relationship
* **Referential** - Any other MV attribute of type *reference* which is *indexed* will also create a queryable relationship  named for that attribute or attribute-pair (*e.g. member/memberOf, manager/directReports, managedBy/managedObjects*).
* **Lookup** - A non-reference field which nontheless links to a number of entities in the Metaverse or World space via a field that is mapped.

## Lifecycle

Metaverse objects require connected sources in order to exist;  a metaverse object with no connectors cannot exist because its primary key is generally determined by one or more attributes in the first/last connected source.

The system automatically *tombstones* Metaverse objects that have no connectors, removing them from visiblity,  but keeping their state on disk for archive/auditing purposes.  If a new MV object is created with the same key,  none of the previous instance's values will be re-used and the logic is blind to whether a tombstone of an MV object may exist or not.

The thresholds for how long a tombstone exists on disk before being deleted, and how long each attribute's value is retained are both configurable in the Value Tracking configuration in the Metaverse Schema.

* When a world object is used to create a Metaverse object (via its first connector), this is called **Projection**
* When additional world objects subsequently map to an existing Metaverse object, this is called a **Join**
* When a world object is deleted, moves out of scope, or is no longer eligible for metaverse sync, the connector is deleted and this is called a **Disconnection**.  
    * If no connectors remain, the metaverse object is **Retired**
    * If the world mapping declares some sources as *Authoritative*, at least one of these must remain connected to prevent the Metaverse object from being retired.

### Projection
Metaverse objects can be created four ways:
1. **Structurally**

    Some container objects, such as OUs (organizational units), parent DNS zones, etc. are inferred from the *Metaverse Type Hierarchy* and are automatically created as needed and removed when empty. 

1. **Projection** action in **Custom Logic** attached to a World Type

    When a World with *World type mappings* runs a *Sync*, attached logc can run and decide to **Project** a World object into the Metaverse if it is not already connected.

1. **Projection Rules**

    When a World with *World type mappings* runs a *Sync*, one or more static **projection rules** can be defined to specify basic logic (limited to a boolean conditional expression tree) used to determine if an unconnected world object should project into a metaverse object. 

1. **Manually**

    Once a *World type mapping* exists, you can manually project items of that type.

### Joins

Subsequent connectors to an existing metaverse object can be created three ways:

1. **Join** action in **Custom Logic** attached to a World Type
Similarly to a projection, a **Join** is possible via custom logic in a World Type sync event.
1. **Join Rules**
Static join rules defined on a World Type Mapping indicate one or more *(World field-MV Attribute)* pairs that anchor the relationship
1. **Manually**
Once a *World type mapping* exists, you can manually join items of that type to Metaverse objects of a compatible type.

### Retirement

The schema for a Metaverse type determines which Source(s) are authoritative for the lifecycle of the object.
* If no sources are set to be authoritative,  the object exists in the Metaverse for as long as Sources are connected.
* If one or more sources are set to be authoritative,
    * The object tracks which Source is its source of authority (SOA) -- initially defaulting to the Source that projected it
    * If the object is disconnected from its SOA,  and a different authoritative source has a connector,  the SOA switches to the next available authoritative source, based on *World mapping precedence* 
    * If the object is left without any connectors to authoritative sources,  the metaverse object goes into *retired* status
        * The remaining connectors can have one of three actions applied, based on the configuration for the world mapping:
            1. **Disconnect** the connectors
            1. **Permanently Disconnect** the connectors (which prevents the World objects from re-joining future metaverse objects without intervention)
            1. **Deprovision** the connectors, which either runs custom deprovisioning logic, or stages a *Pending Delete* on the World object, causing it to be deleted in the Source system if an Export is run.

## Attribute Flow
Two configuration items exist on **World Types** which dictate how data is flowed:
* **Field Selection** determines which *World Fields* Silo reads from in the first place.  Fields not included in *Field Selection* are not imported into World space, not cached, and are not mappable to the Metaverse.
* **Field Mappings** determine which *World Fields* are mapped to which *Metaverse Attributes*, and any necessary conversions or adapters.  *Field Mappings* are limited to metaverse attributes which are valid on any of the *Metaverse Types* that the *World Type* is compatible with.
Field Mappings are one of two types:
    * **Import** mappings flow data from the World to the Metaverse
    * **Export** mappings allow Metaverse data to be exported back to the World source 

### Import
When data is imported from the World source, all fields selected in *Field Selection* are imported into World space.
### Attribute Synchronization
When a World synchronization runs:
* World fields mapped for *Inbound Sync* with newly updated values will trigger an *inbound synchronization* to the Metaverse.
    * Other World's may synchronize data that supercedes, overwrites, joins with, or contributes to the data, if mapped to the same attributes.
    * If data which contributes to a MV Object's attributes flagged as its **Key** or **Parent** will trigger an *MV Rename* 
* After all worlds' *inbound synchronization* has run:
    * Newly updated Metaverse attributes mapped for *Outbound Sync* to world fields will create a *Pending Update* object on the connector, queue for if/when an **Export** job runs.
    * If a World field is staged for an update which is flagged as its **Key** or **Parent** fields, a *Pending Rename* object is queued on the connector.
