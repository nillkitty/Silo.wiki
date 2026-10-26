## Connection
> **Status: Current.** Describes `IConnection` (`Contracts/Connectors/IConnection.cs`) as it is.

A **Connection** is one configured link from a Silo to a data source, made by a [Connector](Connector). Connections are listed under the Silo in the Explorer, saved in the Silo's `Connection` table (see [Global Database](GlobalDb)), and reconnected when the Silo is reopened (the Silo's *Reconnect Connections* and *Remember Connections* preferences).

A connection that cannot be restored when the Silo opens is shown as a pending connection, which can be retried or forgotten.

Each connection has its own child component container (`IContainerHost`, `IProvider<Container>`).

### Members
| Member | Description |
|--|--|
| `Connector` | The connector that made it |
| `ConnectionState` | `true` connected, `false` disconnected, `null` connectionless |
| `IsConnected` | True when connected or connectionless |
| `State` | An object describing the current connection state (the connector's state type) |
| `DisplayText` | What to call it in lists (the name given when it was created), or null |
| `IsInTree` | Whether it is shown in the Explorer |
| `Node` | The tree node that represents it |
| `PersistentConfig` | The serialized configuration kept in the Silo |
| `TempConfig` | Serialized configuration that temporarily overrides the saved one |
| `Metadata` | Arbitrary metadata |
| `GetHostname()` | The destination host (for TLS checks and the status bar) |
| `InitAsync(ConnectContext)` | Initializes the connection, (re)connecting if needed, and creates its tree nodes |
| `Connect(cancel)`, `Disconnect()` | Connect to or disconnect from the source |
| `Remove()` | Removes the connection from the Silo and the tree |
| `BuildWindow()` | Builds (doesn't show) the connection's configuration window, if it has one |

### See Also
* [Connector](Connector)
* [Connectors](Connectors)
* [Navigation](Navigation)
