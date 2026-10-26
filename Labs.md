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
> **Status: Partly implemented.** Eight Labs exist and open from the **Analysis** menu. The table lists each Lab's subject type and its panes as they are today; Image Lab and some of the shared features are *(planned)*.
Labs are mini applications that let you experiment on a specific type of item (while saving your settings, configured presents and components, notes, and output in your Silo).

## Built-in Labs

<table style="border-collapse:collapse">
<thead>
<tr><th>Lab</th><th >Subject Type</th><th >Description</th><th >Panes (Aspects)</th></tr>
</thead>
<tbody>
<tr><td >Web Lab</td><td >URLs as <code>Uri</code></td><td >Open web pages/webapps in a WebView for detailed inspection and experimentation.</td><td >DOM<br>Style<br>Network<br>Console</td></tr>
<tr><td >Regex Lab</td><td >RegexDoc</td><td >Build and test Regex expressions against a suite of samples, tests, and benchmarks</td><td >Matches<br>Replace &amp; Split<br>Explain<br>Reference<br>Code</td></tr>
<tr><td >Syntax Lab</td><td >SyntaxRecord</td><td >Build and test Syntax definitions used by the Silo to classify string data and prefabricate UI elements</td><td >Details</td></tr>
<tr><td >Parser Lab</td><td >IDataSpec</td><td >Tokenizer/Parser design lab</td><td >Tokens<br>Syntax<br>Combinators<br>Samples<br>Tests<br>Terminal</td></tr>
<tr><td >Schema Lab</td><td >SchemaDraft</td><td >Paradigm-agnostic schema designer with multiple targets</td><td >Outline<br>JSON<br>Promote</td></tr>
<tr><td >QR Code Lab</td><td >QrDoc</td><td >All purpose QR code design and generation facility</td><td >Options<br>Anatomy<br>Text<br>Read</td></tr>
<tr><td >Stream Lab</td><td >StreamSetup</td><td >Work through Stream-based data (e.g. one char, byte, or value at a time) in a linear fashion with tape-deck like transport controls (as though you&#39;re dubbing a tape)</td><td >Properties<br>Adapters<br>Text<br>Cuts<br>Log</td></tr>
<tr><td >Menu Lab</td><td >MenuDoc</td><td >Visual designer for menus (contextual, menubar, or dropdown)</td><td >JSON<br>XAML</td></tr>
<tr><td >Image Lab <i>(planned)</i></td><td >Image</td><td >In-app image editor/converter with extensible plugin model for tools, filters, and generators</td><td >Images<br>Palettes<br>Clipboard<br>Undo<br>Tools<br>Filters<br>Layers</td></tr>
</tbody>
</table>

Every Lab also has the shared panes below (Library, Recent, Presets, Problems, Parameters) and a terminal in its status bar.

## Lab Characteristics

### Terminology
| Term      | Meaning                                                                                                                                                   |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lab       | The plugin, in general, responsible for a specific type of Lab                                                                                            |
| Instance  | An instance of a Lab -- each instance can only work on one Subject/document at a time                                                                     |
| Subject   | The "current document" of the Lab -- the value or object being experimented with or designed                                                              |
| Part      | An sub-entity of the Subject (usually a nested child or some component) which is interactive in the Lab (at the very least is tracked under Undo history) |
| Aspect    | A slice of the Subject's functionality or properties that relate to a specific Aspect (e.g. the DOM in Web Lab).                                          |
| Tool *(planned)* | A mode that the lab can enter. Only one tool can be active at a time. A tool can be global or specific to a given Aspect.                                 |
| Parameter | A property that the user can change (or at least see) the value of                                                                                        |
| Preset    | A stored combination of parameter values that can be applied to items of the relevant type                                                                |
| Prefab *(planned)* | A fully-predefined instance of a Subject (whole or a Part) that can be added as-is                                                                        |
| Template  | A mostly-predefined instance of a Subject/Part with placeholders for values provided at design time by the user                                           |



### Common to All Labs

| Pane or UI | Description | 
|--|--|
| **Library** | A pane containing all of the items in your Silo that this lab can open, plus templates
| **Recent** | A pane containing your most recently opened subjects
| **Presets** | Saved parameter combinations, applied with one click
| **Problems** | A pane that shows validation errors, unhandled exceptions, or anything else broken (Labs that report problems)
| **Parameters** | The subject's parameters, editable
| **Terminal** | A mini-CLI baked into the status bar, used for power users, diagnostics, automation, and tool development
| **Aspect Panes** | Panes (sub-windows) that are tied to the current Subject or some focused/selected part of its anatomy
| **Favorites** *(planned)* | A pane tracking items you've favorited in the Silo that can be opened in this lab
| **Lab Tools** *(planned)* | Modes that a lab can be in (like a paint program).  If a lab doesn't use any, it is perpetually in **Select** mode
| **Tool Panes** *(planned)* | Panes (sub-windows) that are tied to the current Tool
| **Importers/Exporters** *(planned)* | Plugins that allow exporting or importing directly to/from file

### Common to Some Labs

| Pane or UI | Description | 
|--|--|
| **Anatomy** | The primary view of a Subject and its Parts -- in Labs that make use of such a deconstruction
| **Hierarchy** | A tree-like view for showing an items hierarchy
| **History** | A timeline like view for labs that track detailed history or changes
| **Tests** | Regression or validation tests that can be defined and run (and re-run) on a subject throughout design
| **Samples** | Canned data used as an input into Tests -- e.g. samples of text to test Regex's on
