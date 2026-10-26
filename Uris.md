## URIs
> **Status: Partly implemented.** What works today is listed first. The scheme kinds, the namespace reference and the custom alias namespaces below are the design and are *(planned)* except where noted.

### Today
| Scheme | Used for |
|--|--|
| `file:` | File system locations ([File connector](Connectors)) |
| `reg:`, `hklm:`, `hkcu:`, `hkcr:`, `hku:`, `hkcc:`, `hkpd:` | Registry locations ([Registry connector](Connectors)) |
| `wmi:` | WMI namespaces, classes and instances: `wmi:///[namespace/]Class[/@]`, `wmi://server/…` |
| `ldap:`, `ldaps:`, `adsi:` | Directory locations ([LDAP connector](Connectors)) |
| `http:`, `https:` | Web locations ([Web connector](Connectors)); also how a Silo is opened from a URL |
| `silo:` | Internal identifiers only, never registered with Windows: e.g. `silo:///active/#security/secrets/<id>` for things in the active Silo, `silo:lab/<id>`, `silo:table/<id>`, `silo:dialog/<name>` |
| `{bind:…}`, `{perf:…}`, `{push:…}`, `{silo:…}` | Live-value tokens in diagram cells (not URIs as such; see Diagrams) |

The **URI** connector shows the URI namespaces Silo knows as a tree in the Explorer.

### Design *(planned)*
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

### URI Namespace Reference
```

// Icon lookup
icon:<name>                 See Icons

// Item 
item:/<type>/<...>          References a specific item.  Most types use the default PathProvider which 
                            allows the argument to either by an item's globally unique name, user nickname,
                            full path, URI, or Guid.   Some types have special handlers which override the
                            syntax of this parameter.

silo:item/<type>/<...>      Same function as item: but is registered and can be called outside the Silo app (e.g. hyperlinks in email or web.)
                            Obviously this requires Silo be installed.
                            
silo:/Node/<...>            References a node in the navigation tree by its path

silo:/{guid}                References any object with a Guid

// Search

// Actions

// Custom Namespaces
// Some extensions register custom namespaces that are aliases for a
// given point in a different (e.g. item:) namespace.  These are a few
// examples, you may encounter:

// [/dn[?[attributes][?[scope][?[filter][?extensions]]]]]

// Namespace            Target                                  Example
reg:                    silo://Provider/Registry                reg:///HKEY_CURRENT_USER/Software
ms-sql:                 silo://Provider/MsSql                   ms-sql://server.local:1433/Database
sql:                    silo://Provider/MsSql                   sql://server.local:1638/Database
adsi:                   silo://Provider/Adsi                    adsi://
adds:                   silo://Provider/Adsi                    adds://dc=contoso,dc=com?name,domainNameDns??(objectClass=person)
ldap:                   silo://Provider/Ldap                    ldap://ldap.server.local/cn=Computers,dc=contoso,dc=com???(ObjectCategory=person)
clr:                    silo://Provider/Runtime                 clr:System.IO.FileInfo
clr-namespace:          silo://Provider/Runtime                 clr-namespace:System.Diagnostics
static:                 silo://Provider/Runtime                 static:System.Net.ServicePointManager/SslCertificateValidationCallback
type:                   silo://Provider/Runtime                 type:Silo.OpenSilo
smb:                    silo://Provider/File                    smb://file-server.local/share/path/file.txt
scp:                    silo://Provider/Ssh                     scp://username@ssh-box.local/path/to/file.txt
sftp:                   silo://Provider/Ssh                     sftp://username@ssh-box.local/path/to/file.txt
ssh:                    silo://Provider/Ssh                     ssh://username@ssh-box.local
mcp:                    silo://Provider/Mcp                     mcp://hostname.local/path
api:                    silo://Provider/Api                     api://hostname.local/path
lit:                    silo://Provider/Literal                 lit:42
env:                    reg:///HKEY_LOCAL_MACHINE/Environment   env:COMPUTERNAME
%{letter:char}:         file:///${letter}:/                     C:/Windows
hkcu://%a/              reg://${a}/HKEY_CURRENT_USER/   hkcu:/Software/Microsoft/currentVersion
hkcr://%a/              reg://${a}/HKEY_CLASSES_ROOT/   hkcr:/txtfile
hku://%a/               reg://${a}/HKEY_USERS/          hku:/S-1-5-18/Environment

// Combine the 32- and 64-bit views of the registry
hkcux://%a/             reg://${a}/32+64/HKEY_CURRENT_USER/ 
hklmx://%a/             reg://${a}/32+64/HKEY_LOCAL_MACHINE/ 

// Combine the system and user views
hkup://%a/              reg://${a}/32+64/HKEY_CURRENT_USER,HKEY_LOCAL_MACHINE/
hkdown://%a/            reg://${a}/32+64/HKEY_LOCAL_MACHINE,HKEY_CURRENT_USER/
hk://%a/                reg://${a}/32+64/HKEY_LOCAL_MACHINE&HKEY_CURRENT_USER/

ms-any://               hk://Software/Microsoft
win-any://              hk://Software/Microsoft/Windows&Windows NT/
win-cv://               win-any://CurrentVersion
arp://                  win-cv://Uninstall

svc-reg://              hklm://SYSTEM/CurrentControlSet/Services
shell-reg://            hkcu://Software/Microsoft/Windows/CurrentVersion/Explorer/
tcp-interface://        svc-reg://Tcpip/Parameters/Interfaces
usf://                  shell-reg://User Shell Folders
mru://path/             shell-reg://TypedPaths
mru://doc/              shell-reg://RecentDocs
mru://run/              shell-reg://RunMRU
mru://rdp/              hkcu:/Software/Microsoft/Terminal Server Client/Servers
mru://dialog/visit      shell-reg://ComDlg32/LastVisitedPidlMRU
mru://dialog/opensave   shell-reg://ComDlg32/OpenSavePidlMRU
mru://dialog/opensave   shell-reg://ComDlg32/CIDSizeMRU

timezone://             win-cv://Time Zones
paths-reg://            win-cv://App Paths

// App activation only
silo:                       Activates the Silo app
silo:open/<local path>      Opens a specific local Silo
silo:fetch/<url>            Fetches and opens a silo from a URL
silo:import/<local path>    Imports a file as data into the current open Silo
silo:add/<url>              Fetches a document from the URL and adds it as data to the current Silo
silo:connect                Pops open the New Connection dialog if a Silo is opened
silo:connect/<type>/<data>  Pops open the New Connection dialog, selects a connector, and pre-fills arguments optionally
silo:discover/<url>         Pops open the Web Inspector tool to the supplied URL
silo:tool/<name>/<args>     Pops open a Silo tool by name, passing any supplied args.
silo:extension/<id>         Pops open the Extensions window and navigates to the extension identified by the provided extension id
silo:extension/find/<q>     Pops open the Extensions window and searches for the search term supplied
silo:signal/<name>/<args>   Invokes a configured Signal

```
