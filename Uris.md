## URIs
Silo uses URIs for a number of identifiers which are detailed below:

| Scheme Kind | Schemes | Example | Description |
|--|--|--|--|
| Literal | **data:, tel:, fax:** | `data:text/plain;hello world%21`<br />`integer:67` | Literal URIs are self-contained, holding all of the necessary data in the URI itself.  These never need to connect to anything.
| Physical | **file:, http:, ldap:, wmi:, etc**  | `file:///C:/sales.xlsx`<br />```wmi://Win32_Printer#Name/BOBPRINT``` | Physical URIs are URIs tied to a resource via its native physical (e.g. filesystem or directory) path.
| Application | **silo:** | `silo://C:/users/clabretro/khloe.silo`<br />`silo://example.net/public/example.silo`<br/>`silo:?open`<br />`silo:?activate` | [App URIs](SiloUri) are registered with the system registry and are used to open the app to a specific Silo, Connector, Connection, Node, and/or Command.  You can use app URIs to link someone with the SIlo app to a Silo document on their computer or a UNC path or web server.
| Nav | **silo:** | `silo:/Conn/FileConnector/C:/windows/system32`<br />`silo:walk/RegistryConnector/./HKLM/Software/Silo` |  URI which maps nominally to a specific node by walking a path of node name/ID's pursuant to the exact order and state things are or are not loaded in.
| Virtual | **item:** | `item:/Contact/Mewkirk, Maggie` | Virtual URI's allow resources to be projected, mapped, and mounted to an arbitrary tree designed and stored in the Active silo
| Search | **find:** |  `find:sql:sqlserver.local:1433/Contoso?SELECT * FROM Customers`  | Seach URIs configure a Search or Query and optionally run it.
| Action | **do:** | `do:/connector/disconnect` | Action URIs invoke an action within a Silo
| Icon | **icon:** | `icon:network.svg` | Gets an image from the embedded assembly resources, or falls back to using a known URL to download relevant icon images.|