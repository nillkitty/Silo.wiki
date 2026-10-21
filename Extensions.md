# Extensions

## Extension Specification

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

| Service Type | Description |
|--|--|
| ISiloLoader | Service used to open Silo documents.
| INewSiloBuilder | Service that creates new Silo documents (possibly from a template/recipe)
| INavManager | Manages the navigation tree, node lifecycle, events, expand/collapse, etc.
| ITerminalProvider | Manages the terminal pane
| IDocumentNameProvider | Generates default document names
| IPrompter | Handles modal dialog messages
| IReflectionProvider | Handles discovery of loaded assemblies, types, and indexing of types, type names, and their characteristics

### Plugins / Multi-provider

| Service Type | Description |
|--|--|
| IConnector | A connector to a data source type,  owns and manages Connections of that connector type.
| IDetailer | A plugin that details data objects
| IDataProvider | See [Data](Data)
| IFileFormat | Supoprt for opening/importing a type of file/format of file
| ISiloEncryption | Extends support for Silo-level encryption
| IPreference | A user preference added to the settings window
| IScriptProvider | Provides scripting support for new script languages/types
| IToggle | A preference that is boolean in nature (and gets a checkmark in menus)
| ITool | A tool available in the Tools menu.
| IVisualizer | A data vizualization plugin


### Type-Based Strategies

| Service Type | Description |
|--|--|| IDiscovery<TComponent> | 

### Factory Product 

| Service Type | Description |
|--|--|

### Discovered Services

| Service Type | Description |
|--|--|
