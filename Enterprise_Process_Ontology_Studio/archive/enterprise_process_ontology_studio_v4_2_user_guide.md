# Enterprise Process Ontology Studio v4.2 — Comprehensive User Guide

**Enterprise Process Ontology Studio v4.2** is a zero-install, single-file browser modeling environment that unifies **OMG BPMN 2.0** visual process design with **OWL/RDF** semantic knowledge engineering. Designed within the **Executable Knowledge Architecture (EKA)** framework, v4.2 introduces hierarchical process decomposition through **Embedded SubProcesses (`bpmn:SubProcess`)**, cross-process orchestration through **Call Activities (`bpmn:CallActivity`)**, and complete BPMN-to-OWL semantic serialization in both **Turtle (`.ttl`)** and **RDF/XML (`.rdf`)**.

---

## 1. What's New in v4.2 (Upgrade Highlights from v4.1)

| Capability | v4.1 Baseline | v4.2 Enhancement |
| :--- | :--- | :--- |
| **Hierarchical SubProcesses (`bpmn:SubProcess`)** | Flat task and gateway modeling within a single process level | Full support for embedded `bpmn:SubProcess` elements with an in-place **`+` / `−`** canvas toggle and inspector toggle switching between collapsed (`140×90`) and expanded (`380×220`) states. |
| **Cross-Process Call Activities (`bpmn:CallActivity`)** | Independent process diagrams without semantic call bindings | First-class `bpmn:CallActivity` support with a **Link Process (`🔗`)** modal (inspired by Camunda), binding `calledElement` in BPMN XML and emitting `ex:callsProcess` triples in OWL/RDF. |
| **Process Hierarchy Target Highlighting** | Active diagram highlight only | Selecting a linked `CallActivity` highlights its target process in the left **Process Hierarchy** with an amber border and **`LINKED`** badge, plus a one-click **Open Target** jump button. |
| **Expanded OWL/RDF Class & Property Vocabulary** | Core `ex:Project`, `ex:Process`, `ex:Activity`, `ex:Event`, `ex:Gateway` | Adds `ex:SubProcess ⊑ ex:Activity`, `ex:CallActivity ⊑ ex:Activity`, `ex:callsProcess`, `ex:includesLane`, and `ex:isAssignedTo`. |
| **Ontology Model Tree Grouping** | Basic element listing | Dedicated **SubProcess (`⊞`)** and **CallActivity (`⇄`)** branches in the **Ontology Model Tree** with drag-to-canvas reuse. |

---

## 2. Studio Architecture & Three-Pane Layout

The v4.2 workspace is organized into a top command header and three synchronized panes:

1. **Top Menu & Brand Header Bar:**
   * **Brand Identity:** Displays the **EKA BPMN** mark, application title, and **`v4.2`** release badge.
   * **Menu Bar:** `File`, `Edit`, `Export`, `View`, and `Help`.
   * **Quick Actions:** One-click **`+ SubProcess`**, **`+ Call Activity`**, **`OWL / RDF`** inspector modal, **`Diagram | Split | Ontology`** layout switcher, and **Light/Dark (`☀️` / `🌙`)** theme toggle.
2. **Left Sidebar (Project Umbrella, Hierarchy & Ontology Tree):**
   * **Project Umbrella (`BPMN:PROJECT`):** Defines the root project name (`ex:Project`) and **Base Ontology IRI** (e.g., `http://example.org/eka/process#`).
   * **Process Hierarchy:** Lists all processes in the project, allowing instant switching and **`+ Process`** creation.
   * **Active Diagram Elements:** Real-time list of all BPMN elements in the currently open diagram.
   * **Domain Ontology Classes:** Custom enterprise `owl:Class` tags (e.g., `OrderEntity`, `FulfillmentStage`, `RegionalTaxRule`) that can be assigned to any BPMN element.
   * **Ontology Model Tree:** Semantic classification tree (`SubProcess`, `CallActivity`, `Participant`, `Event`, `Gateway`, `FlowNode`, `SequenceFlow`) supporting click-to-select and drag-to-canvas reuse.
3. **Center Pane (BPMN 2.0 Modeling Canvas):**
   * Powered by `bpmn-js`, featuring a quick-insert palette strip (`◯ Start`, `▭ Task`, `◇ XOR`, `⊞ SubProcess`, `⇄ CallActivity`, `◉ End`), interactive context pads, and dynamic **`+` / `−`** overlay buttons on SubProcesses.
4. **Right Sidebar (Element & Semantics Inspector):**
   * Context-sensitive property editor for BPMN labels (`rdfs:label`), **IRI Scope** (`Process Specific` vs. `Ontology Global`), live **Computed OWL/RDF IRI** preview, SubProcess expand/collapse controls, CallActivity process linker, Domain Ontology Class selector, `rdfs:comment`, and custom key-value properties.

---

## 3. Menu Reference & Keyboard Shortcuts

### 3.1 Top Menu Commands

* **File:**
  * `New Project`: Resets the workspace to a clean single-process starter project.
  * `Load v4.2 Sample Project`: Loads the multi-process *Order-to-Cash Orchestration* + *Regional Tax & Invoicing* reference demo.
  * `Save Project (.proj.json)` / `Open Project (.proj.json)`: Serializes or restores the entire multi-process project, including diagrams, custom annotations, SubProcess states, and CallActivity links.
  * `Import BPMN (.bpmn / .xml)` / `Export Active BPMN (.bpmn)`: Standards-compliant OMG BPMN 2.0 XML import and export.
* **Edit:** `Undo` (`Ctrl+Z`), `Redo` (`Ctrl+Y` / `Ctrl+Shift+Z`), `Copy` (`Ctrl+C`), `Cut` (`Ctrl+X`), `Paste` (`Ctrl+V`), and `Delete Selected` (`Del` / `Backspace`).
* **Export:**
  * `Inspect & Export Turtle (.ttl)` / `Download .ttl File`
  * `Inspect & Export RDF/XML (.rdf)` / `Download .rdf File`
  * `Export Diagram (.svg)` / `Export Diagram (.png)`
* **View:** Switch between `Split Mode (Canvas + Ontology)`, `Diagram Only`, and `Ontology & RDF View`, plus `Zoom In`, `Zoom Out`, and `Fit to Viewport`.

### 3.2 Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| **`Ctrl + Z` / `Cmd + Z`** | Undo last modeling or semantic edit |
| **`Ctrl + Y` / `Ctrl + Shift + Z`** | Redo last undone action |
| **`Ctrl + C` / `Cmd + C`** | Copy selected BPMN element and its semantic annotations |
| **`Ctrl + X` / `Cmd + X`** | Cut selected BPMN element |
| **`Ctrl + V` / `Cmd + V`** | Paste copied BPMN element onto the active canvas |
| **`Delete` / `Backspace`** | Delete selected element from canvas and ontology |

---

## 4. Step-by-Step Modeling & Semantic Workflows

### 4.1 Working with Embedded SubProcesses (`bpmn:SubProcess`)
1. Click **`+ SubProcess`** in the header bar or **`⊞ SubProcess`** in the canvas toolbar.
2. A collapsed `bpmn:SubProcess` (`140×90`) is placed inside the active lane or process.
3. Click the **`+`** badge at the bottom center of the SubProcess shape (or click **Toggle Expand / Collapse (`+ / −`)** in the right inspector) to expand it to `380×220` so you can model internal activities, events, and gateways.
4. Click **`−`** to collapse it back while preserving its semantic metadata and IRI (`<baseIri><Scope>_SubProcess_<Name>`).

### 4.2 Linking Processes with Call Activities (`bpmn:CallActivity`)
1. Ensure your project has at least two processes in **Process Hierarchy** (or click **`+ Process`** to create a reusable child process).
2. Click **`+ Call Activity`** (`⇄ CallActivity`) in the main process to place a `bpmn:CallActivity` and automatically open the **Link Call Activity to Target Process** dialog (or select an existing Call Activity and click **`🔗 Link Process`** in the inspector).
3. Select the target process from the modal list. The studio automatically:
   * Sets `calledElement` on the BPMN 2.0 `CallActivity` element.
   * Updates generic labels to `Call: <TargetProcessName>`.
   * Highlights the target process in **Process Hierarchy** with an amber **`LINKED`** badge.
   * Provides **Open Target** (to jump directly into the child process diagram) and **Unlink** actions in the inspector.

### 4.3 Configuring IRI Scope & Domain Ontology Classes
* **IRI Scope:**
  * **Process Specific (Default):** Scopes the element IRI to its parent process (`<baseIri><ProcessName>_<ElementName>`), ensuring distinct individuals for local steps.
  * **Ontology Global:** Scopes the element IRI to the project umbrella (`<baseIri><ProjectName>_<ElementName>`), enabling identical shared concepts across multiple processes to resolve to the same OWL individual.
* **Domain Ontology Classes:** Click **`+ Class`** in the left sidebar to define enterprise domain concepts, then assign them via the **Domain Ontology Class** dropdown in the right inspector to emit dual `rdf:type` assertions.

### 4.4 Cross-Process Element Reuse via Drag-and-Drop
* Drag any element from the **Ontology Model Tree** in the left sidebar and drop it onto the active BPMN canvas to instantiate a reusable copy of that element type and label.

---

## 5. Generated OWL / RDF Ontology Specification

Click **`OWL / RDF`** in the top header to inspect or download the live knowledge graph in **Turtle (`.ttl`)** or **RDF/XML (`.rdf`)**.

### Core Ontology Schema Emitted by v4.2
```turtle
ex:Project a owl:Class .
ex:Process a owl:Class .
ex:Activity a owl:Class .
ex:SubProcess a owl:Class ; rdfs:subClassOf ex:Activity .
ex:CallActivity a owl:Class ; rdfs:subClassOf ex:Activity .
ex:Participant a owl:Class .
ex:Lane a owl:Class .
ex:Event a owl:Class .
ex:Gateway a owl:Class .
ex:FlowNode a owl:Class .
ex:SequenceFlow a owl:Class .

ex:hasProcess a owl:ObjectProperty ; rdfs:domain ex:Project ; rdfs:range ex:Process .
ex:hasElement a owl:ObjectProperty ; rdfs:domain ex:Process ; rdfs:range owl:Thing .
ex:callsProcess a owl:ObjectProperty ; rdfs:domain ex:CallActivity ; rdfs:range ex:Process .
ex:includesLane a owl:ObjectProperty ; rdfs:domain ex:Participant ; rdfs:range ex:Lane .
ex:isAssignedTo a owl:ObjectProperty ; rdfs:domain ex:Activity ; rdfs:range ex:Lane .
```

### Example SubProcess & CallActivity Triples
```turtle
<http://example.org/eka/process#OrderToCashOrchestration_SubProcess_FulfillmentPreparation>
  a ex:SubProcess, ex:FulfillmentStage ;
  rdfs:label "Fulfillment Preparation" ;
  rdfs:comment "Embedded subprocess grouping warehouse allocation and picking steps." .

<http://example.org/eka/process#OrderToCashOrchestration_Call_CallRegionalTaxInvoicing>
  a ex:CallActivity, ex:RegionalTaxRule ;
  rdfs:label "Call: Regional Tax & Invoicing" ;
  ex:callsProcess <http://example.org/eka/process#GlobalOrderFulfillment_RegionalTaxInvoicing> .
```