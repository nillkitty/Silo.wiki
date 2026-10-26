## Interfaces
> **Status: Current.** Every interface declared in the Silo project (public and internal), grouped by how it is used. Generated from the code on 2026-10-26; the old design-only interfaces are listed under [Not in the code yet](#not-in-the-code-yet) at the end.

The project declares 196 interfaces. They are used in a handful of ways:

* **Plug-ins**: you implement one and register it; the app finds every implementation.
* **App services**: the app has one implementation and asks the container for it.
* **Capabilities**: optional extras an object can have. The app checks for them with `is` (connectors, connections, node models, document views, the Silo's database, Lab sessions).
* **Data shapes**: how data, types and transforms are passed around.
* **Markers and placeholders**: declared for later; *Nothing yet* in the tables below means no class implements them.

In the tables, **Members** counts the properties, methods, events and indexers the interface itself declares (not inherited ones). **Implemented by** lists the classes, records and structs that name it in their own base list (their subclasses are not repeated); *Through* names the interfaces that extend it when nothing implements it directly.

### Groups
* [Plug-ins](#plug-ins) (18)
* [App services](#app-services) (21)
* [Connectors and connections](#connectors-and-connections) (21)
* [Explorer and navigation nodes](#explorer-and-navigation-nodes) (11)
* [Clipboard](#clipboard) (6)
* [Document tabs, windows and views](#document-tabs-windows-and-views) (17)
* [The Silo's database](#the-silos-database) (19)
* [Connected data](#connected-data) (18)
* [Types, values and syntaxes](#types-values-and-syntaxes) (7)
* [Transforms, validation and processing](#transforms-validation-and-processing) (11)
* [Data definitions and the world model](#data-definitions-and-the-world-model) (6)
* [Labs](#labs) (10)
* [Diagrams and live bindings](#diagrams-and-live-bindings) (5)
* [Preferences](#preferences) (3)
* [Debug tools](#debug-tools) (6)
* [Reflection](#reflection) (12)
* [Shared building blocks](#shared-building-blocks) (5)
* [Not in the code yet](#not-in-the-code-yet)

### Plug-ins
Implement one and register it; the app finds every implementation and offers it (menus, the New Connection dialog, Open dialogs, URL handling...). Interfaces marked **[RequireRegistration]** must carry a `[Singleton]`/`[Transient]` attribute (analyzer SILO001 makes a missing one a build error). `IActionProvider<T>` is the exception: it is found by reflection, with no attribute.

| Interface | Registration | Members | Implemented by | What it is for |
|--|--|--|--|--|
| `IConnector` | `[RequireRegistration]` | 8 | `ConnectorBase<TModel, TState>`, `RegistryConnector`, `VirtualRoot<TModel, TState>` | A kind of data source Silo can connect to; makes connections. See [Connector](Connector). |
| `ITool` | `[RequireRegistration]` | 12 | `ToolBase` | A tool in the Tools menu and toolbar, opened as a window or a dock pane (`ToolBase`). |
| `ILab` | `[RequireRegistration]` | 9 | `LabBase<TValue>` | A Lab: a workbench for studying one kind of value (Analysis menu). See [Labs](Labs). |
| `IDiscovery<TComponent>` | `[RequireRegistration]` | 3 | `DomainDiscovery`, `DriveDiscovery`, `KnownFolderDiscovery` and 2 more | Finds instances of something at startup or on demand (drives, known folders, domains, browsers...). |
| `IBrowserProvider` | Container | 3 | `RegisteredBrowserProvider` | Discovers the web browsers installed on the computer. |
| `ITypeProvider` | Container | 2 | `DynamicTypeProvider`, `EnumTypeProvider`, `MetaverseTypeProvider` and 5 more | Resolves type names with one prefix (`clr:`, `dyn:`, `syntax:`, `enum:`...). See [Types](Types). |
| `IUriProvider` | Container | 5 | `RegistryUriProvider`, `WebConnector` | Claims URI schemes, and says whether to register them with Windows. |
| `IUriProvider<TNative>` | Container | 1 | `RegistryUriProvider`, `WebConnector` | An `IUriProvider` that parses its URIs into native locations (registry keys...). |
| `IUriResolver` | Container | 2 | `PrivateUriResolver`, `PublicUriResolver` | Turns a URI into what it addresses (the public and the private resolver). |
| `IFileFormat` | Container | 3 | `CharacterCollectionFormat`, `JsonFormat`, `MarkdownFormat` and 3 more | Ties a content type to file extensions (JSON, YAML, XML, Markdown...). |
| `IImageFormat` | Container | 2 | `ImageFormat` | A picture format Windows can decode and usually encode (PNG, JPEG, GIF, BMP, ICO, TIFF). |
| `IDocumentWriter<TContent>` | Container | 1 | `CharacterCollectionFormat` | A format that can also write documents (the character collection formats, images). |
| `IActionProvider<TNodeType>` | Reflection | 2 | `FileActions`, `OpenInLabActions`, `PreferenceTextActions` and 4 more | Adds commands to the Node menu and right-click menu of every node whose model is a `TNodeType`. Found by reflection. |
| `IActionProvider` | Reflection | 1 | `FileActions`, `OpenInLabActions`, `PreferenceTextActions` and 4 more | The non-generic side of `IActionProvider<T>`, so providers can be asked without knowing `T`. Implement the generic one. |
| `INamespace` | Container | 7 | `FileNamespace`, `Registry` | A realm whose native paths convert to URIs (the file system, the registry). |
| `IPreferenceProvider` | `[RequireRegistration]` | 1 | `ModelBase` | Has preferences to show and change; every `ModelBase` is one. |
| `IScriptProvider` | `[RequireRegistration]` | 0 | *Nothing yet* | A file format that can also be run. Declared, nothing implements it. |
| `IAboutBox` | — | 1 | *Nothing yet* | Contributes to the About box. Declared, nothing implements it. |

### App services
One implementation, registered as a singleton; code asks the container for it (`App.Require<T>()`, `App.Resolve<T>()`) and calls it.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IAppIdentity` | 6 | `AppIdentity` | The app's name, icon, accent colour, splash screen and About box. |
| `IShellExecute` | 5 | `ShellExecutor` | Hands paths and URLs to Windows, as a double-click in Explorer would. |
| `IShellPaths` | 7 | `ShellPaths` | The registry roots used to register Silo with the Windows shell. |
| `IUrlInfo` | 4 | `SystemUrlHandler` | Which programs handle a URL scheme in Windows. |
| `IBrowserManager` | 4 | `BrowserManager` | Finds and launches web browsers. |
| `INewSiloDialog` | 1 | `DefaultNewSiloDialog` | Shows the New Silo dialog. |
| `IPlaceholderPopulationDialog` | 3 | `DefaultPlaceholderPopulationDialog` | Asks for the values of a template's placeholders. |
| `INewSiloBuilder` | 2 | `SqliteNewSiloBuilder` | Creates a new Silo file (the SQLite builder). |
| `ISiloLoader` | 1 | `SqliteSiloLoader` | Opens a Silo file (the SQLite loader). |
| `ISaveConflictResolver` | 1 | `SaveConflictPrompt` | Asks the person how to resolve a conflict when a synced Silo changed remotely. |
| `IResourceIndex` | 4 | `ResourceIndex` | Indexes the app's images, SVGs, XAML and embedded files (the Icon Viewer). |
| `IReflectionProvider` | 10 | `AppDomainReflectionProvider` | Loads assemblies and lists the types the app may construct, through filters. |
| `ITypeClassifier` | 1 | `NamespaceTypeClassifier` | Sorts runtime types into groups by namespace. |
| `ISecretProtector` | 6 | `DpapiSecretProtector` | Locks a Silo's data key so only the right person can open it (DPAPI). |
| `ISiloEncryption` | 4 | `SiloEncryption` | Seals and opens a Silo's secrets with its data key. |
| `ILocalPortOwnershipProvider` | 3 | `WindowsLocalPortOwnershipProvider` | Finds the process that owns a local socket (who is calling Silo's local port). |
| `IStateManager` | 2 | `StateManager`, `StateManager<TModel, TState>` | Makes and tracks connection state objects. |
| `IStateManager<TModel, TState>` | 3 | `StateManager`, `StateManager<TModel, TState>` | The typed form of `IStateManager`. |
| `IContainerHost` | 1 | `App` | Has a component container of its own (the app; every connection). |
| `IDocumentNameProvider` | 1 | *Nothing yet* | Names documents. Asked for, but nothing implements it. |
| `IPrompter` | 4 | *Nothing yet* | A prompt with a list to pick from. Asked for, but nothing implements it. |

### Connectors and connections
What a connection is, and the optional extras a connector or connection can have. The app checks for each extra with `is`.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IConnection` | 16 | `ConnectionBase<TModel>`, `FileConnection`, `LdapConnection` and 4 more | One configured link from a Silo to a data source. See [Connection](Connection). |
| `IConnectionState` | 3 | `ConnectionState`, `ConnectionlessState`, `FileState` and 3 more | Whether a connection is connected, failed or disposed. |
| `IAsyncConnector` | 1 | `FileConnector` | A connector whose connections take time to make, so they are made off the UI thread. |
| `IUriConnector` | 2 | `FileConnector`, `LdapConnector`, `RegistryConnector` and 2 more | A connector that connects to URIs: the URI and Destinations tabs use it. |
| `IConnectorUi` | 2 | `ConnectorBase<TModel, TState>`, `RegistryConnector`, `WebConnector` | A connector with its own setup page in the New Connection dialog. |
| `IConnectorSetup` | 6 | `AutoSetup (in ConnectorsTab)`, `MessageSetup (in ConnectorsTab)`, `UriFieldSetup` | One such setup page: the fields, whether they are valid, the connection request they make. |
| `IDestinationSource` | 1 | `RegistryConnector` | A connector that lists destinations of its own (registry hives...). |
| `IAutoConnectable` | 1 | `RegistryConnector` | A connector that can connect to a known context with no arguments. |
| `IAuthenticatable` | 1 | `LdapConnector` | A connector that accepts a credential in its connection request. |
| `IWindowsAuthenticatable` | 1 | *Nothing yet* | A connector that can sign in as the current Windows user. Nothing implements it. |
| `IDestination` | 1 | `AppDestination`, `Destination`, `WebDestination` | Somewhere a connection can go, as a URI (web pages, app destinations). |
| `IProvider<TType>` | 2 | Through `IConnection` | Hands objects of a type to a receiver (connections hand over their component container). |
| `IProvider` | 1 | Through `IConnection` | The non-generic side of `IProvider<T>`. |
| `IReceiver<TType>` | 2 | *Nothing yet* | Receives objects of a type from a provider. Nothing implements it. |
| `IReceiver` | 1 | *Nothing yet* | The non-generic side of `IReceiver<T>`. |
| `ICredential` | 2 | `Credential` | A credential: it configures a sink (a connection) to sign in. |
| `ICredentialSink` | 1 | `SqlConnection`, `WebConnection` | Something a credential can be applied to (web and SQL connections). |
| `IUserPasswordSink` | 1 | `LdapCredentialSink` | A sink that signs in with a user name and password (LDAP). |
| `IBrowser` | 6 | `ShellBrowser` | An installed web browser: its program, version, and a way to open an address. |
| `IInternalBrowser` | 1 | `InternalBrowser` | A browser inside Silo (a window of its own instead of another program). |
| `ILocalConfig` | 1 | Through `IBrowser` | Something whose settings live on the computer and can be read again at any time (browsers). |

### Explorer and navigation nodes
Implemented by the object behind a tree node (its model, the node's `DataContext`). Each one the model implements adds something: a node, details in Properties, a view, commands, a realm badge.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `INodeProvider` | 2 | `DiConnector`, `FileModel`, `LdapModel` and 4 more | Provides a node for the Explorer tree (connections, tools, documents). |
| `INodeProvider<TModel>` | 2 | `DiConnector`, `FileModel`, `LdapModel` and 4 more | The typed form: the node stands for a `TModel`. |
| `INodeDetails` | 5 | `FileModel`, `FolderModel`, `LdapModel` and 6 more | The name, type, icon and the detail rows the Properties pane shows. |
| `INodeViewProvider` | 1 | `FileModel`, `RegistryModel` | Builds the view shown when the node is opened in a tab. |
| `ICommandProvider` | 1 | `AppNavNode`, `CommandList`, `ExplorerNode` and 3 more | Commands the object offers for itself (Node menu, right-click, toolbar). |
| `IModelHolder` | 1 | `AppNavNode`, `ExplorerNode` | A node (Explorer or navigation) that stands for a model object: commands are looked up for the model. |
| `IRealmed` | 2 | `PreferenceDetails`, `SavedItem`, `SecretDetails` | Says which of the Silo's databases the item is kept in (the realm badge). |
| `ILocatable` | 1 | *Nothing yet* | Has a URI. Nothing implements it. |
| `INavManager` | 1 | `NodeHost` | Adds nodes to a part of the tree (`NodeHost`). |
| `IOverridableNode` | 9 | `AppNavNode`, `ExplorerNode` | A node that can be relabelled, re-iconed or hidden in Author mode. |
| `IDesignMenuSource` | 2 | `DesignSource (in PaletteWindow)` | Offers its own Author-mode design menu (Ctrl+right-click). |

### Clipboard
Implemented by models and controls that take part in Cut, Copy and Paste.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `ICopyable` | 4 | Through `ICuttable` | Can be copied: contributes formats (text, HTML, its own data) to the clipboard. |
| `ICuttable` | 5 | *Nothing yet* | Can be cut: copied now and removed once a paste takes it. |
| `IPastable` | 3 | *Nothing yet* | A container that can receive what is on the clipboard. |
| `IClipboardSurface` | 1 | `ExplorerView` | A control that knows better than the focus what is selected (the Explorer). |
| `IClipboardWriter` | 4 | `ClipboardWriter` | Collects the formats for one copy or cut. |
| `IClipboardData` | 7 | `ClipboardSnapshot`, `ExternalClipboardData` | The clipboard as a paste sees it. |

### Document tabs, windows and views
Implemented by views and windows. The main window checks a tab's content for these to pin it, save it, or extend the Edit menu.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDocumentContent` | 3 | `TableDocumentView`, `TextEditorView` | A view in a tab that can ask to be kept (pinned) and can rename its tab. |
| `IDocumentCloseGuard` | 1 | `TextEditorView` | A view that can refuse to close while it has unsaved work (the text editor). |
| `IEditContributor` | 1 | `SheetEditorView`, `TableDocumentView`, `TextEditorView` | Adds the document's own entries to the Edit menu (tables, sheets, the text editor). |
| `IWindowLayout` | 2 | `LabWindow`, `MainWindow` | A window that remembers how its parts are arranged (the main window, Lab windows). |
| `IUiBuilder<TModel>` *(internal)* | 1 | `DefaultUiBuilder<TModel>` | Builds a UI for a model (`DefaultUiBuilder`). Internal. |
| `IViewModel<TType>` | 1 | *Nothing yet* | A view model for a type. Nothing implements it. |
| `IViewModelBinder` | 2 | *Nothing yet* | Finds the view model type for a model. Nothing implements it. |
| `IToggle` | 7 | *Nothing yet* | A switch with a header, icon and checked state. Nothing implements it. |
| `IAppliesTo<TTarget>` | 1 | Through `IControlMod`, `IWindowChrome` | Applies a change to a control or window. |
| `IWindowChrome` | 0 | `ModalDialogAttribute` | An `IAppliesTo<Window>` (the modal-dialog attribute). |
| `IControlMod` | 0 | *Nothing yet* | An `IAppliesTo<Control>`. Nothing implements it. |
| `IEditorProvider` | 1 | Through `IEditor<TType>` | Provides an editor. Declared, nothing implements it. |
| `IEditor<TType>` | 2 | *Nothing yet* | An editor for a type. Declared, nothing implements it. |
| `IView` | 0 | *Nothing yet* | Marker for a view. No members, nothing implements it. |
| `IInspector` | 1 | *Nothing yet* | Provides an inspector. Nothing implements it. |
| `IVisualizer` | 0 | *Nothing yet* | Marker. No members, nothing implements it. |
| `ITerminalProvider` | 0 | *Nothing yet* | Marker. No members, nothing implements it. |

### The Silo's database
Facets of a Silo's database provider (`OpenSilo.Data`); `SqliteDatabaseProvider` implements most of them. Code checks the one it needs (`silo.Data is IStoredStore store`), so a provider can leave any out. See [Databases](Databases).

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDatabaseProvider` | 8 | `SqliteDatabaseProvider` | The database behind a Silo: its items, the person's access, saving, copying and importing files. |
| `ISiloFile` | 10 | `SqliteDatabaseProvider` | A provider whose Silo lives in a file: its path and format, its remote and upload state, save events, conflict handling, conversion to the archive format. |
| `ISiloUserContext` | 6 | `SqliteUserContext` | The current person's access: whether they own the Silo, can read, write, author or develop, and whether it is a Solo Silo. |
| `IDatabaseChanges` | 1 | `SqliteDatabaseProvider` | Tells the owner the document changed, so it can be marked unsaved. |
| `IStoredStore` | 4 | `SqliteDatabaseProvider` | The `Stored` table: values of any shape kept as text. |
| `IPreferenceStore` | 2 | `SqliteDatabaseProvider` | The `Pref` table: preferences, per person or shared. |
| `ISecretStore` | 4 | `SqliteDatabaseProvider` | The `Secret` table: sealed secrets. |
| `IConnectionStore` | 3 | `SqliteDatabaseProvider` | The `Connection` table: the Silo's connections. |
| `INodeStateStore` | 2 | `SqliteDatabaseProvider` | The `Node` table: how the Explorer tree was left. |
| `IWindowStore` | 4 | `SqliteDatabaseProvider` | The `Window` table: window places and the dock layout. |
| `IEnumStore` | 7 | `SqliteDatabaseProvider` | The Silo's enums (`MvEnum`, `MvEnumValue`). |
| `ISyntaxStore` | 6 | `SqliteDatabaseProvider` | The Silo's syntaxes (`MvSyntax`). |
| `IDataBindingStore` | 4 | `SqliteDatabaseProvider` | The `DataBinding` table: live bindings used by diagrams. |
| `IDiagramStore` | 4 | `SqliteDatabaseProvider` | The `Diagram` table: draw.io diagrams kept in the Silo. |
| `ITableStore` | 4 | `SqliteDatabaseProvider` | The authored tables (`AuthoredTable`). |
| `IPastedStore` | 1 | `SqliteDatabaseProvider` | The raw data of every paste, so a table can be traced back to it. |
| `ISchemaStore` | 2 | *Nothing yet* | Classes, attributes and type relations for the Schema Lab. Nothing implements it yet. |
| `ISiloRemote` | 4 | `HttpSiloRemote` | Where a synced Silo is pulled from and pushed to (HTTP, git). |
| `IGitSiloRemote` | 8 | `GitSiloRemote` | A git remote: commit, branch, stash, pull. A placeholder: `GitSiloRemote` does none of it yet. |

### Connected data
The shapes data is offered in: providers that hold sources, sources that hold items, and documents read from files. See [Connected Data](Data).

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDataNode` | 0 | Through `IDataProvider`, `IDataSource` | Marker shared by data providers and data sources. |
| `IDataProvider` | 1 | Through `IDocumentProvider<TContent>`, `IFlatDataProvider`, `IHierarchicalDataProvider` | Gives access to data sources, through a tree or a flat list. |
| `IFlatDataProvider` | 1 | `MarkdownDataProvider` | A provider with a flat list of sources (a Markdown file's tables and lists). |
| `IHierarchicalDataProvider` | 3 | *Nothing yet* | A provider whose sources are in a tree. Nothing implements it. |
| `IDataSource` | 6 | `DocumentBase<TContent>` | A source of data, at the level of a `FROM` clause. |
| `ITabularDataSource` | 3 | `MarkdownTableDataSource` | A source of rows with named columns. |
| `IListDataSource` | 3 | `MarkdownListDataSource` | A source of list items, each with optional nested items. |
| `IListItem` | 3 | `MarkdownListItem` | One entry of an `IListDataSource`. |
| `IStructuredDataSource` | 6 | `JsonDocument`, `XmlDocument`, `YamlDocument` | A source of structured data as a `JToken` tree (JSON, XML, YAML documents). |
| `IObservableDataSource` | 3 | *Nothing yet* | A source that says when items appear or change, instead of being asked again. Nothing implements it. |
| `IDocumentProvider<TContent>` | 1 | `CharacterCollectionFormat`, `JsonFormat`, `MarkdownFormat` and 2 more | Reads documents of a type out of a file (each file format). |
| `IDocument<TContent>` | 0 | `DocumentBase<TContent>` | A document read by a provider (`DocumentBase`). |
| `IFormat` | 1 | Through `IFileFormat` | A content format with a Content-Type (the base of `IFileFormat`). |
| `IArchiveFormat` | 1 | `ZipFormat` | An archive format that can be opened (zip). |
| `IArchivedDirectory` | 4 | `ZipArchivedDirectory` | A folder inside an opened archive. |
| `IArchivedFile` | 6 | `ZipArchivedFile` | A file inside an opened archive. |
| `IDataSpec` | 10 | `CsvSpec`, `DataDefinition`, `ParserDataSpec` | A named data format that can be recognised in a stream and read (CSV, data definitions, Parser Lab specs). |
| `IFormatProvider` | 0 | *Nothing yet* | Marker. No members, nothing implements it. |

### Types, values and syntaxes
How Silo names and describes the type of a value. See [Types](Types) and [Data Typing](DataTyping).

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IType` | 6 | `DefinedEnum`, `DefinedSyntax`, `DynamicType` and 1 more | A type, from any provider: its kind, name, namespace, prefix, shape and URI. |
| `ISyntax` | 3 | `StoredSyntax` | Rules for validating a string and turning it into a value (stored syntaxes). |
| `IValue` | 6 | *Nothing yet* | A value with what Silo needs to show it: its source, unit and tags. Nothing implements it. |
| `IValueSource` | 0 | *Nothing yet* | Where a value came from. Nothing implements it. |
| `IUnit` | 2 | *Nothing yet* | A unit of measure, such as ounces. Nothing implements it. |
| `ITag` | 2 | *Nothing yet* | A marker of origin, such as "Prod". Nothing implements it. |
| `IVariableScope` | 1 | `Namespace (in YourConstants)`, `PendingConstantScope`, `VariableScope` | Where an expression's variables come from (your constants, pending ones). |

### Transforms, validation and processing
Steps that change, check or summarise data.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDataTransform` | 10 | Through `IDataTransformGroup` | One step that turns an item into zero, one or many items (filter, conversion, split). |
| `IDataTransformGroup` | 11 | `DataTransformGroup` | An ordered set of transforms that is itself a transform. |
| `ITransformContext` | 5 | `TransformContext` | What a run offers the transforms in it. |
| `IValidatable` | 1 | `Unit` | Has a `Validate` method. |
| `ISoftValidate` | 1 | `SoftValidator<TType>` | Validates by returning an exception instead of throwing it. |
| `IDetailer` | 0 | *Nothing yet* | Marker. No members, nothing implements it. |
| `ISummarizer` | 0 | *Nothing yet* | Marker. No members, nothing implements it. |
| `IJobAction` *(internal)* | 0 | *Nothing yet* | An action a job can run. Internal, nothing implements it. |
| `IConditionalMod<TSelf>` | 1 | Through `IStreamTransform<TSelf>` | A change that decides whether it applies. Nothing implements it. |
| `IStreamTransform<TSelf>` *(internal)* | 1 | Through `IEdgeEncoding` | A conditional change applied to a stream. Internal, nothing implements it. |
| `IEdgeEncoding` *(internal)* | 0 | *Nothing yet* | A stream transform for edge encodings. Internal, nothing implements it. |

### Data definitions and the world model
Parts that are written in XAML: data definitions (binary formats) and the world database's schema.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDefPart` | 0 | `Byte`, `Bytes`, `DefinitionBase<TContract>` and 4 more | Anything allowed as a child of a data definition. |
| `IHasArity` | 1 | `Capture`, `DataDefinition` | A definition part that may repeat. |
| `IWorldPart` | 1 | `WorldSync`, `WorldType` | Something owned by a World (and nestable inside one in XAML). |
| `IWorldTypePart` | 1 | `WorldField`, `WorldMapping` | Something owned by a World type (fields, mappings). |
| `IRuntimeRef` | 4 | `RuntimeRef<TTarget>` | A reference to another part by name, resolved when first used (so XAML can point forward). |
| `IDataspace` | 3 | *Nothing yet* | A realm raw binary data can be read from and written to. Nothing implements it. |

### Labs
The contract between a Lab window and the session it shows. `LabSession<T>` implements the session side, `LabWindow` the window side; a Lab overrides what it needs. See [Labs](Labs).

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `ILabSession` | 19 | `LabSession<TValue>` | One Lab window's work: the value, the main view, inspectors, menus, actions and terminal commands. |
| `ILabHost` | 3 | `LabWindow` | What the window offers its session: bringing up its panes. |
| `ILabModel` | 15 | `LabSession<TValue>` | What a session says about its model: subject and part types, the parts, aspects, tools, commands and parameters. |
| `ILabProblems` | 4 | `LabSession<TValue>` | The session's problems, for the Lab's Problems pane. |
| `ILabLibrary` | 2 | `LabModelLibrary`, `LabSession<TValue>` | The items in the Silo the Lab can open. |
| `ILabRecent` | 1 | `LabSession<TValue>` | Reopening what was opened lately. |
| `ILabPresets` | 1 | `LabSession<TValue>` | Settings worth keeping as presets. |
| `ILabLive` *(internal)* | 1 | `ImageLabSession`, `MenuLabSession`, `QrLabSession` and 3 more | Tells live inspectors to redraw. Internal. |
| `ILabReporter` *(internal)* | 1 | `LabSession<TValue>` | Told about a problem outside the session (a value that would not open). Internal. |
| `ILabCreator` *(internal)* | 1 | `LabWindow` | Uses a prefab or template: asks for placeholders, then adds the parts. Internal. |

### Diagrams and live bindings
Live values and links inside draw.io diagrams. The diagrams themselves are kept through `IDiagramStore`.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDiagramDataProvider` | 3 | `DataBindingService`, `PushedValueProvider`, `SiloModelData` | A named source of live values a diagram cell binds to with a `{scheme:path}` token. |
| `IDiagramLinkHandler` | 1 | `SiloModelLinkHandler` | Acts on a link clicked in a diagram (select a node, open a window). |
| `IDiagramContentSource` | 2 | `SiloModelDiagramSource` | Makes the generated layer of a diagram (the cells Silo owns) and says when to redo it. |
| `IBindingSource` | 3 | `PerfCounterSource` | Opens readers for one URI scheme of a data binding (`perf:`). |
| `IBindingReader` | 1 | `Reader (in PerfCounterSource)` | Samples one bound source, on a background thread. |

### Preferences
Preferences the person can see and change.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IPreference` | 11 | `Preference` | One preference, wherever it is kept: a model property, a global shortcut. |
| `IPreference<T>` | 2 | `Preference` | A preference whose value is a `T`. |
| `IGlobalShortcutPref` | 8 | `GlobalShortcutPref` | A preference that binds a global shortcut key to an action. |

### Debug tools
Debug-level surfaces and adorners. See [Debug Tools](DebugTools).

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IAdorner` | 2 | `DebugAdornerBase<TType>` | A debug adorner drawn on a control. |
| `IAdorner<TType>` | 1 | `DebugAdornerBase<TType>` | An adorner for controls showing a `TType` (`DebugAdornerBase`). |
| `IDebug<TType>` | 1 | *Nothing yet* | Contributes debug surfaces for a type. Nothing implements it. |
| `IDebugSurface` | 2 | *Nothing yet* | A debug surface added to the UI. Nothing implements it. |
| `IDebugMode` | 1 | *Nothing yet* | Controls debug mode. Nothing implements it. |
| `IAdornmentManager` | 4 | *Nothing yet* | Turns the author, developer and debug adorners on and off. Nothing implements it. |

### Reflection
Filters for what `IReflectionProvider` lists, and loading descriptions.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IReflectionFilter` | 2 | Through `IAssemblyFilter`, `IConstructorFilter`, `IEventFilter` | Says which reflected members to ignore. |
| `IReflectionFilter<TType>` | 1 | Through `IAssemblyFilter`, `IConstructorFilter`, `IEventFilter` | A filter for one kind of member. |
| `IAssemblyFilter` | 0 | `StockAssemblyFilter` | Filters assemblies (`StockAssemblyFilter`). |
| `ITypeFilter` | 0 | *Nothing yet* | Filters types. Nothing implements it. |
| `IInterfaceFilter` | 0 | *Nothing yet* | Filters interfaces. Nothing implements it. |
| `IPropertyFilter` | 0 | *Nothing yet* | Filters properties. Nothing implements it. |
| `IMethodFilter` | 0 | *Nothing yet* | Filters methods. Nothing implements it. |
| `IConstructorFilter` | 0 | *Nothing yet* | Filters constructors. Nothing implements it. |
| `IEventFilter` | 0 | *Nothing yet* | Filters events. Nothing implements it. |
| `IFieldFilter` | 0 | *Nothing yet* | Filters fields. Nothing implements it. |
| `IAssemblyReference` | 1 | *Nothing yet* | A reference that can load an assembly. Nothing implements it. |
| `ILaunchable` | 3 | Through `IScriptProvider` | A program and arguments that can be started. Nothing implements it. |

### Shared building blocks
Small interfaces used across the other groups.

| Interface | Members | Implemented by | What it is for |
|--|--|--|--|
| `IDisplayName` | 1 | `Busy (in LdapState)`, `DataVerb`, `LdapState` and 1 more | Has a name to show (connector states, data verbs, credentials, types...). |
| `ILogContext` | 1 | `ModelBase` | Has its own logger (every `ModelBase`). |
| `IShellTypeOptions` | 2 | *Nothing yet* | Options for registering a file or protocol type with Windows. Nothing implements it. |
| `IPersistentWorkspace` | 0 | `SiloWorkspace` | A workspace kept on disk between runs. No members yet. |
| `IRow` *(internal)* | 0 | `CheckRow (in FormDialog)`, `ChoiceRow (in FormDialog)`, `NumberRow (in FormDialog)` | A row of the Unicode Explorer's form dialogs. Internal. |

### Not in the code yet
These appeared in the earlier design of this page. None of them is declared in the code; what does the job today is noted.

| Interface | Meant for | Today |
|--|--|--|
| `IDisplay<TType>` | Display formatter | — |
| `IToolboxItem` | Toolbox item | — |
| `IMenu` | Menu | — |
| `IRelationProvider` | Relation provider | — |
| `IRelation` | Node relation | — |
| `INodeAction` | Node action | `IActionProvider<T>` and `ICommandProvider` |
| `IMultiNodeAction` | Action on several nodes | — |
| `IMenuProvider` | Menu provider | — |
| `IStatusProvider` | Status provider | — |
| `IDesignView<TModel>` | A model's design view | `IDesignMenuSource` (the Author-mode design menu) |
| `IView<TModel>` | A view for a model type | Only the non-generic `IView` marker exists |

### See Also
* [Extensions](Extensions)
* [Namespaces](Namespaces)
* [Connector](Connector)
* [Labs](Labs)
