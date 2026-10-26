> **Status: Current.** The namespaces of the Silo project as of 2026-10-25, with the number of types in each. `Silo.Tests.*` (tests) and `Silo.Analyzers` (the registration analyzer) are separate projects and aren't listed.

| Namespace | Types | Description |
| -- | --: | -- |
| Silo | 8 | The core App, AppIdentity, Branding, the MainWindow, Program, Global Usings, and global extensions |
| Silo.Assets | 1 | The index of the app's embedded resources |
| Silo.Bindings | 11 | Data and action bindings |
| Silo.Cli | 1 | CLI mode-specific classes |
| Silo.Clipboarding | 20 | Clipboard interaction and clipbord type format support |
| Silo.Commanding | 44 | Implementations of ICommand |
| Silo.Connectors | 41 | Root namespace for connectors |
| Silo.Connectors.Discovery | 6 | Root discovery providers |
| Silo.Connectors.File | 28 | Filesystem connector |
| Silo.Connectors.Ldap | 16 | LDAP/AD/ADSI connector |
| Silo.Connectors.Sql | 31 | MSSQL connector |
| Silo.Connectors.System | 30 | System connectors: Registry, WMI |
| Silo.Connectors.Virtual | 19 | Connectors to data not actually on an external server (e.g. registered DI services, the URI handling tree, ..) |
| Silo.Connectors.Web | 13 | Web-based connectors |
| Silo.Contracts | 30 | Root namespace for all interfaces, contracts, DTOs, and related enums |
| Silo.Contracts.Connectors | 10 | Contracts related to connected data |
| Silo.Contracts.ConnectorServices | 6 | Contracts for auxiliary functionality connectors can implement |
| Silo.Contracts.Core | 50 | Core contracts |
| Silo.Contracts.Core.Data | 4 | Core data-oriented contracts |
| Silo.Contracts.Resources | 3 | Resource access contracts |
| Silo.Contracts.UI | 15 | UI-related contracts |
| Silo.Converters | 5 | Value converters |
| Silo.Credentials | 5 | Credential management |
| Silo.Crypto | 4 | Cryptography |
| Silo.DataDefs | 9 | Dynamic data definitions |
| Silo.DataSync | 1 | Data synchronization classes |
| Silo.DbModel | 5 | Root namespace for data models |
| Silo.DbModel.Global | 22 | Global (Z) database |
| Silo.DbModel.Meta | 23 | Metaverse (Y) database |
| Silo.DbModel.Sqlite | 26 | SQlite-common functionality |
| Silo.DbModel.Temp | 13 | Scratch (X) database |
| Silo.DbModel.Universal | 3 | Universal (U) database |
| Silo.DbModel.Worlds | 24 | World (W) database(s) |
| Silo.Design | 20 | Author-mode functionality (pink) |
| Silo.Diagnostics | 5 | Debug-mode functionality |
| Silo.Drawio | 3 | Root namespace for all Diagramming |
| Silo.Drawio.Extensions | 3 | What the Silo plugin adds to draw.io: menu items and palettes |
| Silo.Drawio.Host | 11 | The .NET side of the embedded draw.io editor and the Silo plugin: the view, runtime and protocol |
| Silo.Drawio.Live | 11 | Silo-driven diagram content: live value bindings, click-through links, generated layers |
| Silo.Drawio.Mx | 9 | draw.io XML (mxfile/mxGraphModel) and the cells Silo generates |
| Silo.Drawio.Options | 13 | How restricted a draw.io pane is: options, profiles, the options window |
| Silo.Explorer | 9 | Handles the explorer pane. |
| Silo.Expressions | 24 | Handles expression parsing |
| Silo.Extensions | 2 | Extension types |
| Silo.Hosting | 8 | Launch semantics, CLI arguments, exit codes, etc. |
| Silo.Hotkeys | 17 | Global hotkey functoinality |
| Silo.Labs | 62 | Root namespace for Lab experiences |
| Silo.Labs.Menus | 20 | Lab: Menu Lab |
| Silo.Labs.Parser | 71 | Lab: Parser Lab |
| Silo.Labs.Qr | 33 | Lab: QR Lab |
| Silo.Labs.Regexes | 27 | Lab: Regex lab |
| Silo.Labs.Schemas | 45 | Lab: Schema lab |
| Silo.Labs.Streams | 56 | Lab: Stream lab |
| Silo.Labs.Syntaxes | 12 | Lab: Syntax lab |
| Silo.Labs.Web | 6 | Lab: Web lab |
| Silo.Meta | 1 | Meta layer |
| Silo.Model | 15 | The open Silo (`OpenSilo`) and other models |
| Silo.Model.Metaverse | 1 | Metaverse object models |
| Silo.Nav | 5 | The app navigation fly-out and its views |
| Silo.Parsing | 33 | Data definitions and their matching/splitting (in progress) |
| Silo.Platform | 8 | Windows shell integration: URL handlers, shell commands, the shell browser |
| Silo.Providers | 35 | Root namespace for providers |
| Silo.Providers.Action | 3 | Commands offered for nodes of a given type (`IActionProvider<T>`) |
| Silo.Providers.Archive | 5 | Archive formats |
| Silo.Providers.Crypto | 3 | Secret protection and encryption contracts |
| Silo.Providers.Data | 43 | Data stores and data contracts |
| Silo.Providers.Data.Encoding | 3 | Encodings |
| Silo.Providers.Data.Processing | 2 | Detailers and summarizers |
| Silo.Providers.Data.Shape | 6 | Types, type providers and syntaxes |
| Silo.Providers.Data.Source | 10 | Data sources and data providers |
| Silo.Providers.Data.Sync | 1 | Sync jobs |
| Silo.Providers.Data.Validation | 5 | Validation |
| Silo.Providers.Definitions | 17 | Syntaxes, enums and text definitions |
| Silo.Providers.Document | 23 | Documents and document formats |
| Silo.Providers.Filesystem | 1 | Expanded (folder) Silos |
| Silo.Providers.Format | 29 | File formats: JSON, XML, YAML, Markdown, Zip, character collections |
| Silo.Providers.Network | 7 | Local network information (port ownership) |
| Silo.Providers.Reflection | 19 | Reflection over loaded assemblies and types |
| Silo.Providers.Shell | 17 | Windows shell registration (file types, icons, verbs) |
| Silo.Remote | 9 | Silos opened from URLs (HTTP, git) and their local cache |
| Silo.Settings | 10 | App-wide settings: recent Silos, connection history, file settings |
| Silo.Space | 5 | Namespaces over the file system and registry |
| Silo.Storage | 8 | `Stored<T>` and the person's own constants |
| Silo.Tabular | 25 | Tables typed or pasted into a Silo, and the table editor |
| Silo.Theming | 3 | Light/dark themes |
| Silo.Toolbar | 13 | The main toolbar, its catalog and customization |
| Silo.Tools | 5 | Tools in the Tools menu (`ITool`) |
| Silo.Tools.UnicodeExplorer | 33 | The Unicode Explorer tool and its palettes |
| Silo.Typing | 1 | Syntax and enum definition actions |
| Silo.Ui | 23 | Shared UI pieces and dialogs |
| Silo.Ui.Controls | 1 | App controls: menu bar, toolbar, status bar |
| Silo.Ui.Documents | 6 | Document tabs |
| Silo.Ui.Windows | 12 | The main window and other windows |
| Silo.Ui.Windows.Connecting | 13 | The New Connection dialog |
| Silo.Unicode | 50 | Unicode data, queries, encodings, collections and palettes |
| Silo.ViewModel | 8 | View models |
| Silo.Views | 14 | Views shown in document tabs and app views |
| Typing | 4 | **Stray:** `Definitions/EnumWindow.cs` and `SyntaxWindow.cs` declare `namespace Typing;`, probably meant to be `Silo.Typing` |

No longer exist (were listed here before): `Silo.UI` (the UI namespace is `Silo.Ui`), `Silo.World` (World code is in `Silo.DbModel.Worlds`), `Silo.Model.Sync` (now `Silo.Model.Metaverse`).
