# Extensions
> **Status: Partly implemented.** Silo does **not** load extension assemblies yet: there is no `/Extensions` folder and no `Extension.xaml`, and program files found inside a Silo file are not run (Silo warns about them). Everything below the specification describes how built-in code plugs in today, through the component container: register a class with `[Singleton(typeof(IService))]` or `[Transient(typeof(IService))]` (Telefrag.DI), and interfaces marked `[RequireRegistration]` are checked by the `Silo.Analyzers` analyzer. Each service below says whether it exists and whether anything implements it.

## Extension Specification *(planned)*

A **Silo Extension** meets the following criteria:

1. A .NET Standard or .NET Core dynamic library, as a DLL
2. A resource dictionary located at 
```
pack://application,,,:/YourAssemblyName;component/Extension.xaml
```
which configures how Silo manages your extension.

Extensions are installed by putting them in the `/Extensions` directory relative to the application directory.  

## Extension Services

Extensions are broken into five categories:

| Category | Purpose | Registration | Resolution |
|----------|--|--|--|
| Exclusive Services | Core services that are replacable but can't be combined/mixed. | Yes | Last registered implementation wins
| Plugins / Multi-provider | Fuctionality that allows multiple simultanoeus active registrations  | Yes |  Either uses them all (ITool / Tools Menu) or selects the most applicable candidate (IFileFormat in Silo/Import Data...)
| Factory Product | Interfaces you implement that are the thing provided by a provider,  these 'products' don't themselves get registered as a service. | No | Created by the IProvider&lt;T> providing them. |
| Type-Based Strategies | These are services that take a type argument, and are registered by imeplementations specific to that scope type,  e.g. *IDocument&lt;TType&gt;*.  Within the scope of a target type, last registration wins *typically*. | Yes | Resolved for the needed type scope.
| Discovered Services | Extension types which are activated based on attribute decoration. | No | Found via discovery 

### Exclusive Services 

| Service Type | Description | Today |
|--|--|--|
| ISiloLoader | Service used to open Silo documents. | Implemented (`SqliteSiloLoader`)
| INewSiloBuilder | Service that creates new Silo documents (possibly from a template/recipe) | Implemented (`SqliteSiloBuilder`)
| INavManager | Manages the navigation tree, node lifecycle, events, expand/collapse, etc. | Implemented
| ITerminalProvider | Manages the terminal pane | Declared, not implemented
| IDocumentNameProvider | Generates default document names | Declared, not implemented
| IPrompter | Handles modal dialog messages | Declared, not implemented
| IReflectionProvider | Handles discovery of loaded assemblies, types, and indexing of types, type names, and their characteristics | Implemented (`AppDomainReflectionProvider`)

### Plugins / Multi-provider

| Service Type | Description | Today |
|--|--|--|
| IConnector | A connector to a data source type, owns and manages Connections of that connector type. | Implemented; see [Connectors](Connectors)
| IDetailer | A plugin that details data objects | Declared, not implemented
| IDataProvider | See [Data](Data) | Implemented
| IFileFormat | Support for opening/importing a type of file/format of file | Implemented (JSON, XML, YAML, Markdown, Zip, images, character collections)
| ISiloEncryption | Encrypts what the Silo keeps secret | Implemented for stored secrets (`SiloEncryption`); whole-Silo encryption is *(planned)*
| IPreference | A user preference added to the settings window | Implemented
| IScriptProvider | Provides scripting support for new script languages/types | Declared, not implemented
| IToggle | A preference that is boolean in nature (and gets a checkmark in menus) | Declared; toggles today use the `[Toggle]` attribute
| ITool | A tool available in the Tools menu. | Implemented (Unicode Explorer, draw.io canvas, connection diagram, icon viewer)
| IVisualizer | A data visualization plugin | Declared, not implemented
| ILab | A Lab in the Analysis menu; see [Labs](Labs) | Implemented
| IActionProvider&lt;T&gt; | Commands offered for nodes of a given type (Node menu, right-click, toolbar) | Implemented
| ICommandProvider | Commands an object offers for itself | Implemented
| IDiagramDataProvider | A scheme of live values for diagram bindings (`{scheme:path}`) | Implemented (`bind`, `perf`, `push`, `silo`)
| IAboutBox | Adds to the About box | Declared, not implemented


### Type-Based Strategies

| Service Type | Description |
|--|--|
| IDiscovery<TComponent> | Finds instances of a kind of component (e.g. destinations for the New Connection dialog) |
| IUriProvider&lt;T&gt; | Turns URIs into a type's locations (e.g. registry paths) |

### Factory Product 

| Service Type | Description |
|--|--|

### Discovered Services

| Service Type | Description |
|--|--|
