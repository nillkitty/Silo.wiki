## Connector
> **Status: Current.** Describes `IConnector` (`Contracts/Connectors/IConnector.cs`) as it is.

A **Connector** knows how to reach one kind of data source (the file system, the registry, an LDAP directory…) and creates [Connections](Connection) to it. There is one connector per kind of source. A Silo can hold any number of connections made by it.

### Where connectors come from
The New Connection dialog lists the connectors `ConnectorCatalog` finds:
1. everything registered in the component container as `IConnector` (`[Singleton(typeof(IConnector))]`, `[Transient(typeof(IConnector))]`), then
2. any other public class in the Silo assembly that implements `IConnector` and has a parameterless constructor, since not every connector is registered yet. A connector that is itself a connection (`VirtualRoot`) is only listed when it is registered.

See [Connectors](Connectors) for the built-in ones.

### Members
| Member | Description |
|--|--|
| `Flags` | `ConnectorSetupFlags` (below) |
| `DisplayName` | Human-readable name. Defaults to the type name minus "Connector" (`FileConnector` → "File") |
| `IsConnectionless` | True when `Flags` has `Connectionless` |
| `LastError` | The last error the connector hit |
| `Metadata` | Arbitrary metadata |
| `CreateConnection(ConnectionRequest)` | Creates a connection. The request carries the connector (or a destination URI to find one from), a credential, a destination and a display name |
| `GetStateType()` | The type the connector uses for connection state values |
| `GetState(context)` | The current state for a node's context |

### ConnectorSetupFlags
| Flag | Meaning |
|--|--|
| `None` | Default behaviour |
| `AlwaysRequiresConfig` | Always show the configuration UI, even when the connection's config is saved |
| `RequiresFile` | Takes a local file path as its configuration |
| `Connectionless` | Always "connected"; no Connect, Disconnect or reconnect |
| `BackgroundReconnect` | A broken connection retries in the background |
| `IgnoreIcmpVisibility` | Background reconnection ignores whether the destination answers ping |

### Related interfaces a connector may also implement
`IUriConnector` (takes URIs: used by the URI and Destinations tabs), `IAsyncConnector` (creates connections asynchronously), `IConnectorUi` (supplies its own UI), `IAuthenticatable` (takes credentials), `IDestinationSource` (lists destinations it knows about).

### See Also
* [Connection](Connection)
* [Connectors](Connectors)
