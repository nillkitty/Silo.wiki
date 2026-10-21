<style>
    table td:first-child,
    table th:first-child {
        font-weight: bold;
    }
    table tr:first-child {
        background: #eee
    }
</style>

# Labs
Labs are mini applications that let you experiment on a specific type of item (while saving your settings, configured presents and components, notes, and output in your Silo).

<table style="border-collapse:collapse">
<thead>
<tr><th>Lab</th><th >Principal Type</th><th >Description</th><th >Aspects</th></tr>
</thead>
<tbody>
<tr><td >Web Lab</td><td >URLs as Uri</td><td >Open web pages/webapps in a WebView for detailed inspection and experimentation.</td><td >DOM<br>Network<br>Console<br>Parameters</td></tr>
<tr><td >Regex Lab</td><td >RegexDoc</td><td >Build and test Regex expressions against a suite of samples, tests, and benchmarks</td><td >Library<br>Code<br>Explain<br>Outline<br>Parameters<br>Problems</td></tr>
<tr><td >Syntax Lab</td><td >SyntaxRecord</td><td >Build and test Syntax definitions used by the Silo to classify string data and prefabricate UI elements</td><td >Syntaxes<br>Parameters</td></tr>
<tr><td >Parser Lab</td><td >IDataSpec</td><td >Tokenizer/Parser design lab heaven</td><td >Tokens<br>Syntax<br>Combinators<br>Quantitators<br>Rules</td></tr>
<tr><td >Schema Lab</td><td >SchemaDraft</td><td >Paradigm-agnostic schema designer with multiple targets</td><td >Classes<br>Enums<br>Units<br>Relations<br>Structures<br>Syntaxes</td></tr>
<tr><td >QR Lab</td><td >QrRecord</td><td >All purpose QR code design and generation facility</td><td >Codes<br>Anatomy<br>Text<br>Scan</td></tr>
<tr><td >Stream Lab</td><td >StreamSetup</td><td >Work through Stream-based data (e.g. one char, byte, or value at a time) in a linear fashion with tape-deck like transport controls (as though you&#39;re dubbing a tape)</td><td >Reels<br>Stream Operations<br>Adapters</td></tr>
<tr><td >Image Lab</td><td >Image</td><td >In-app image editor/converter with extensible plugin model for tools, filters, and generators</td><td >Images<br>Palettes<br>Clipboard<br>Undo<br>Tools<br>Filters<br>Layers</td></tr>
<tr><td >Menu Lab</td><td >MenuRecord</td><td >Visual designer for menus (contextual, menubar, or dropdown)</td><td >Commands<br>Application Menus<br>Actions<br>Menu Groups</td></tr>
</tbody>
</table>

# Lab I/O
<table style="border-collapse:collapse">
<thead>
<tr><th >Lab</th><th >Can Load from Silo</th><th >Can Store in Silo</th><th >Can Open <br>from outside Silo</th><th >Can Save <br>outside Silo</th></tr>
</thead>
<tbody>
<tr><td >Web Lab</td><td >Uri</td><td >File, Dynamic from JSON, XML, YAML, Image, Archive</td><td >Uri from File<br>Uri from FileInfo<br>Uri from WebDestination</td><td >Content to File<br>Content to Archive<br>Source to File<br>SourceList to File<br>HAR to File<br>NetExportTrace to File</td></tr>
<tr><td >Regex Lab</td><td >Regex<br>RegexRecord</td><td >RegexRecord</td><td ></td><td >Regex to File</td></tr>
<tr><td >Syntax Lab</td><td >ISyntax</td><td >SyntaxRecord</td><td ></td><td >Syntax to File</td></tr>
<tr><td >Parser Lab</td><td >IDataSpec</td><td ></td><td ></td><td >DataSpec as JSON<br>DataSpec as XAML</td></tr>
<tr><td >Schema Lab</td><td >ISchema</td><td >DraftSchema</td><td ></td><td >Schema as JSON<br>Schema as XSD<br>Schema as LDIF<br>Schema as ProtoBuf/gRPC</td></tr>
<tr><td >QR Lab</td><td >QrRecord<br>Uri</td><td >QrRecord</td><td ></td><td >QrRecord as JSON<br>QrRecord as Image<br>QrRecord as Svg</td></tr>
<tr><td >Stream Lab</td><td >FileStream from File<br>SslStream from IDestination<br>TcpStream from IDestination<br>MemoryStream from NamedMemory</td><td >StreamSetup</td><td >FileStream from File<br>SslStream from Uri<br>NetworkClient as Uri</td><td >StreamSetup as JSON<br>Reel as Binary</td></tr>
<tr><td >Image Lab</td><td >Image from Image<br>Image from WebDestination<br>Image from File<br>Image from ImageSource</td><td >Image</td><td >Image from Image<br>Image from IconFile<br>Image from Atlas<br>Image from Svg</td><td >Image as Image</td></tr>
<tr><td >Menu Lab</td><td >MenuRecord</td><td >MenuRecord</td><td >MenuRecord from JSON<br>MenuRecord from Xaml</td><td >MenuRecord as JSON<br>MenuRecord as XAML</td></tr>
</tbody>
</table>


# Lab Characteristics
<table style="border-collapse:collapse">
<thead>
<tr><th >Lab</th><th >Library</th><th >Terminal</th><th >Favorites</th><th >Problems</th><th >Tests</th><th >Samples</th><th >Presets</th><th >MRU</th><th >History</th><th >Lineage</th></tr>
</thead>
<tbody>
<tr><td ></td><td >Loadable items from the active Silo</td><td >Terminal tucked away in the status bar</td><td >Allow users to track fav items</td><td >List of errors with the state of the current Subject</td><td >Runnable regression tests</td><td >Pre-canned values to run tests on</td><td >Preset configurations for an item</td><td >Most recently used tracking on</td><td >Detail change history tracking</td><td >Hierarchical tree stemming from the subject</td></tr>
<tr><td >All Labs</td><td >☑️ (of Subject type)</td><td >☑️</td><td ></td><td >✔️ unhandled exceptions only</td><td ></td><td ></td><td ></td><td >☑️ Subject<br>☑️ Open/Save Path</td><td >☑️ Undo</td><td ></td></tr>
<tr><td >Web Lab</td><td >☑️Destinations</td><td ></td><td >☑️</td><td >☑️</td><td >☑️</td><td >☑️Uri</td><td >☑️ Device characteristics</td><td >☑️ Console</td><td >☑️ Network<br>☑️ Navigation</td><td >☑️ URI Path &amp; DNS</td></tr>
<tr><td >Regex Lab</td><td ></td><td ></td><td >☑️</td><td >☑️</td><td >☑️</td><td >☑️Text</td><td >☑️ Flags/Evaluation variants</td><td >☑️ Preset</td><td ></td><td >☑️ Dependency Tree</td></tr>
<tr><td >Syntax Lab</td><td >☑️Regex</td><td ></td><td >☑️</td><td >☑️</td><td >☑️</td><td >☑️Text</td><td ></td><td >☑️ Preset</td><td >☑️ Subject State</td><td >☑️ Dependency Tree</td></tr>
<tr><td >Parser Lab</td><td ></td><td ></td><td ></td><td >☑️</td><td >☑️</td><td >☑️Text<br>☑️Bytes</td><td >☑️</td><td >☑️ Preset</td><td ></td><td >☑️ Dependency Tree</td></tr>
<tr><td >Schema Lab</td><td ></td><td ></td><td ></td><td >✔️ validation</td><td ></td><td ></td><td ></td><td >☑️ Preset</td><td >☑️ Subject State</td><td >☑️Type inheritence<br>☑️Interface implementation<br>☑️Unit relation</td></tr>
<tr><td >QR Lab</td><td >☑️ Destinations<br>☑️ Contacts</td><td ></td><td >☑️</td><td >✔️ validation</td><td ></td><td ></td><td >☑️ Size and Style</td><td >☑️ Preset</td><td ></td><td ></td></tr>
<tr><td >Stream Lab</td><td >☑️ Destinations<br>☑️ Parsers</td><td ></td><td >☑️</td><td ></td><td ></td><td ></td><td >☑️ Adapters</td><td >☑️ Setup<br>☑️ Op</td><td >☑️ Op (EDL)</td><td ></td></tr>
<tr><td >Image Lab</td><td >☑️ImageFilter<br>☑️ImageTool<br>☑️Palette<br>☑️Color</td><td ></td><td >☑️</td><td ></td><td >☑️</td><td >☑️ Palettes</td><td >☑️ Filter Presets<br>☑️ Tool Presets</td><td >☑️ Color <br>☑️ Tool<br>☑️ Filter</td><td >☑️ Op</td><td ></td></tr>
<tr><td >Menu Lab</td><td >☑️ Command</td><td ></td><td ></td><td >✔️ validation</td><td >☑️</td><td ></td><td >☑️ Standard Menus<br>☑️ Standard Commands</td><td >☑️ Preset</td><td ></td><td ></td></tr>
</tbody>
</table>
