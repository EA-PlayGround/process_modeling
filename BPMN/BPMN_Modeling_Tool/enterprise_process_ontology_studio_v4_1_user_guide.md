# Enterprise Process Ontology Studio (`v4.1`) — Comprehensive User Guide

**Version:** `v4.1`  
**Standards & Frameworks:** OMG BPMN 2.0, W3C OWL / RDF (RDF/XML & Turtle), SPARQL 1.1, Executable Knowledge Architecture ($EKA = (K, R, \Theta, \Phi, \Gamma)$), Semantic Knowledge Development Lifecycle (SKDL)

---

## Table of Contents

- [Enterprise Process Ontology Studio (`v4.1`) — Comprehensive User Guide](#enterprise-process-ontology-studio-v41--comprehensive-user-guide)
  - [Table of Contents](#table-of-contents)
  - [1. Why I Developed This Tool](#1-why-i-developed-this-tool)
  - [2. What Distinguishes This Tool From Other BPMN Modeling Tools](#2-what-distinguishes-this-tool-from-other-bpmn-modeling-tools)
  - [3. UI Introduction](#3-ui-introduction)
    - [Default Names \& Sample Project Setup](#default-names--sample-project-setup)
    - [Top Menu Bar \& Header Controls](#top-menu-bar--header-controls)
    - [Left Panel: Model \& Project Explorer](#left-panel-model--project-explorer)
    - [Center Panel: Main Canvas \& Context Toolbar](#center-panel-main-canvas--context-toolbar)
    - [Right Panel: Inspector \& Ontology Classes](#right-panel-inspector--ontology-classes)
    - [Resizable Splitters](#resizable-splitters)
  - [4. Key Knowledge for Bridging BPMN to Ontology](#4-key-knowledge-for-bridging-bpmn-to-ontology)
    - [Unique Name \& IRI Scope Handling](#unique-name--iri-scope-handling)
    - [Ontology Structure: Classes, Properties, and Individuals](#ontology-structure-classes-properties-and-individuals)
  - [5. Keyboard Shortcuts](#5-keyboard-shortcuts)
  - [6. Sample Use Case: Participant Assignment \& SPARQL Querying](#6-sample-use-case-participant-assignment--sparql-querying)
    - [Step-by-Step Modeling in Enterprise Process Ontology Studio (`v4.1`)](#step-by-step-modeling-in-enterprise-process-ontology-studio-v41)
    - [Example SPARQL Query: Pool, Lane, and Task Assignments](#example-sparql-query-pool-lane-and-task-assignments)
  - [7. Release History (`v1.0` to `v4.1`)](#7-release-history-v10-to-v41)
  - [8. Welcome Contributions](#8-welcome-contributions)

---

## 1. Why I Developed This Tool

**Enterprise Process Ontology Studio** grew directly out of writing on **Executable Knowledge Architecture ($EKA$)** and working through the **Semantic Knowledge Development Lifecycle (SKDL)**.

In $EKA = (K, R, \Theta, \Phi, \Gamma)$, knowledge is not meant to sit passively in static diagrams or disconnected documents:

- **$K$ (Knowledge):** Domain concepts, entities, axioms, and semantic definitions.
- **$R$ (Relationships & Reasoning):** Structural links, assignments, flows, and semantic inference paths.
- **$\Theta$ (Triggers & Rules):** Events, conditions, gateways, and rule-driven activations.
- **$\Phi$ (Execution):** Operational process flows, orchestration, and machine-readable artifacts.
- **$\Gamma$ (Governance):** Namespace boundaries, naming conventions, reuse rules, and lifecycle control.

As the work moved from the **Preparation arc**—establishing conceptual foundations, domain vocabularies, and structural models—toward the **Execution arc** in **SKDL**, it naturally pointed into the **BPMN**, **DMN**, and **MES** domains:

- **BPMN 2.0** captures end-to-end process orchestration, events, gateways, activities, participants (pools and lanes), and sequence flows.
- **DMN** grounds business rules, decision gateways, and policy-driven tasks.
- **MES** connects process steps to operational execution, resources, and shop-floor or enterprise handoffs.

While writing and testing these ideas, I needed a **hands-on, practical modeling tool** where a process flow, its participants and tasks, and its corresponding **OWL / RDF** ontology representation could be shaped and inspected together rather than rebuilt manually by hand after drawing a diagram. This studio is that hands-on workbench.

---

## 2. What Distinguishes This Tool From Other BPMN Modeling Tools

Most traditional BPMN tools fall into one of two categories: heavy desktop suites with installation or licensing overhead, or diagram-only tools that treat shapes as visual boxes without formal semantic meaning. **Enterprise Process Ontology Studio (`v4.1`)** is designed around four core distinctions:

1. **Single-File Architecture:**  
   The entire studio is delivered as a self-contained HTML application (`Enterprise_Process_Ontology_Studio_v4_1.html`) with no backend server required for modeling, project saving, or RDF/OWL generation.
2. **OS-Agnostic, Browser-Based Access:**  
   Because it runs in modern web browsers powered by `bpmn-js`, it works across **Windows, macOS, Linux, and ChromeOS**—either opened directly from a local file or hosted over HTTP—without OS-specific installers.
3. **Direct Bridge From BPMN to OWL / RDF:**  
   Instead of stopping at visual diagrams or BPMN XML, `v4.1` maps projects, processes, participants (pools/lanes), flow nodes, gateways, events, and sequence flows to **OWL named individuals**, **classes**, **object properties**, `rdfs:label`, `rdfs:comment`, and custom properties—with live **RDF/XML (`.rdf`)** and **Turtle (`.ttl`)** export and an in-app RDF viewer.
4. **Built as a Foundation for EKA:**  
   Every feature—from **Process vs. Global** IRI scope to drag-and-drop element reuse, cross-process reuse highlights, participant assignment relations (`includesLane`, `isAssignedTo`), and ontology exports—supports moving from conceptual models toward executable, queryable knowledge architectures.

---

## 3. UI Introduction

### Default Names & Sample Project Setup

When `v4.1` opens, it initializes a ready-to-explore sample workspace with sensible defaults that you can edit at any time:

![default-names-sample-project-setup](img/userguide/4.1/default-names-sample-project-setup.png)

- **Default Project Name:** `Global Enterprise Process Architecture` (badge displays `Global_Enterprise_Process_Architecture`)
- **Default Ontology Base IRI:** `http://ea-playground.org/ontology/enterprise-process#`
- **Default Process Groups:**
  - `Global Common Processes`
  - `Regional Processes`
- **Default Processes (Diagrams):**
  - `Global Order-to-Cash (O2C)` (in `Global Common Processes`)
  - `Regional Tax & Invoicing` (in `Regional Processes`)
- **Default Domain Ontology Classes:**
  - `CustomerOrder`
  - `CreditAssessment`
  - `FulfillmentSchedule`
  - `RegionalTaxRule`

### Top Menu Bar & Header Controls

![top-menu-bar-header-controls](img/userguide/4.1/top-menu-bar-header-controls.png)

- **Application Title & Project Status Pill:** Displays `Enterprise Process Ontology Studio v4.1`, the current project name, and a status dot (amber when unsaved changes exist; green when saved or freshly loaded).
- **File Menu (`File ▾`):**
  - **New Project:** Resets to the initial sample project structure.
  - **Open .proj / .bpmn:** Imports a saved `.proj.json` project file or loads a `.bpmn` / `.xml` diagram into the active process.
  - **Save Project (.proj) / Save Project As...:** Downloads the full project state (groups, diagrams, BPMN XML, ontology classes, and element annotations) as JSON.
- **Edit Menu (`Edit ▾`):**
  - **Undo** (`Ctrl+Z` / `Cmd+Z`), **Redo** (`Ctrl+Y` / `Cmd+Shift+Z`), **Copy** (`Ctrl+C` / `Cmd+C`), **Cut** (`Ctrl+X` / `Cmd+X`), and **Paste** (`Ctrl+V` / `Cmd+V`).
- **Export Menu (`Export ▾`):**
  - **Project Level:** **Export OWL (.rdf)** (RDF/XML), **Export Turtle (.ttl)** (Turtle syntax), and **Inspect RDF** (opens the modal preview with tabs to switch between `RDF/XML (.rdf)` and `Turtle (.ttl)` plus one-click **Copy RDF**).
  - **Diagram Level:** **SVG** and **PNG** exports of the active canvas.
- **View Menu (`View ▾`):**
  - **Fit Canvas to View**, **Zoom In (+)**, **Zoom Out (-)**, **Diagram Focus**, and **Split Inspector**.
- **Help Menu (`Help ▾`):**
  - Direct links to `bpmn.io`, `W3C OWL`, and the project repository on GitHub.
- **Workspace View Mode Switcher:** Switch between **Diagram**, **Ontology**, and **Split** modes (available on medium/wide viewports and via the View menu).
- **Theme Selection (`🌙 Dark` / `☀️ Light`):** Toggles light and dark styling across the studio surfaces, borders, trees, and canvas backdrop.

### Left Panel: Model & Project Explorer

![left-panel](img/userguide/4.1/left-panel.png)

- **Header Actions:** `+ Group` creates a new process group; `+ Diagram` creates a new process diagram and switches to it.
- **Project Umbrella (`BPMN:PROJECT`):** Editable inputs for **Project Name** and **Ontology Base IRI**.
- **Process Hierarchy:** Shows process groups and their diagrams. Clicking a diagram switches the active canvas. Adding a `+` inside a group creates a diagram in that group. When an element is selected, **other diagrams that reuse that element are highlighted with an amber border** (`process-shared-border`).
- **Active Diagram Elements:** Lists every element in the currently open diagram (events, tasks, gateways, participants/pools/lanes, sequence flows). Clicking an item selects it on the canvas; clicking the trash icon deletes it.
- **Ontology Model Tree:** Aggregates semantic individuals across the project under collapsible categories (`Participant`, `Event`, `Gateway`, `FlowNode`, `SequenceFlow`). Shows scope icons (`📌` for Process scope, `🌐` for Global scope), BPMN type badges, `Pool` / `Lane` tags, and an `IN PROCESS` badge when present in the active diagram. Supports **click-to-select** and **drag-to-canvas** for cross-process reuse and scope toggling.

### Center Panel: Main Canvas & Context Toolbar

![central-panel](img/userguide/4.1/central-panel.png)

- **Context Toolbar:** Edit the active **Process** name inline, reassign its **Group**, and use **Fit View**, **+**, and **−** zoom buttons.
- **Dot-Grid BPMN Canvas (`#canvas-host`):** Powered by `bpmn-js` with left-side palette tools (including a **`•••` Add Anything** quick-add menu), element context pads (including a **`•••` Add Anything** trigger and delete action), connection/labeling support, and drag-and-drop from the Ontology Model Tree.
- **Bottom-Right Badges:** Displays `W3C OWL` and `bpmn.io` side by side.

### Right Panel: Inspector & Ontology Classes

- **Tab 1 — Element & Semantics:**
  ![right-panel-tab1](img/userguide/4.1/right-panel-tab1.png)
  - **Delete Element:** Removes the currently selected element.
  - **Element ID (OWL Individual Local Name):** Displays and allows renaming the local BPMN/OWL identifier.
  - **BPMN-OWL Core Class:** Read-only indicator of the BPMN type (including `bpmn:Participant (Pool)` or `bpmn:Participant (Lane)`).
  - **Label (`RDFS:LABEL`):** Edits the BPMN element label and keeps semantic naming synchronized.
  - **Element IRI Scope:** Choose between **Process Specific** (`ProcessName_Element`) and **Ontology Global Element** (`ProjectName_Element`), paired with a **live computed IRI preview**.
  - **Participant & Resource Object Properties:** Displays derived relations such as `ex:includesLane` (for a Pool) and `ex:isAssignedTo` (for Pools, Lanes, and assigned tasks/elements).
  - **Semantic Description (`RDFS:COMMENT`):** Free-text semantic notes or axioms.
  - **Assigned Domain Ontology Class:** Links the element to a class defined in the **Ontology Classes** tab.
  - **Custom Object / Data Properties:** Add or remove predicate/value pairs (`+ Add`).
- **Tab 2 — Ontology Classes:** Create, rename, edit descriptions for, or remove **Domain Ontology Classes** (`+ Class`).
  ![right-panel-tab2](img/userguide/4.1/right-panel-tab2.png)

### Resizable Splitters

Drag the vertical split handles between the **Left Explorer Panel**, **Center Canvas**, and **Right Inspector Panel** to adjust panel widths to your screen and task.

---

## 4. Key Knowledge for Bridging BPMN to Ontology

### Unique Name & IRI Scope Handling

In BPMN diagrams, labels and IDs can easily collide across multiple processes (for example, two processes both having a `"Validate Credit"` task or `"Start"` event). The studio resolves this through **canonical base names** and **IRI scopes**:

1. **Canonical Base Name Normalization:**  
   Labels and IDs are cleaned and normalized into safe local identifiers (`sanitizeLocalName`), stripping redundant process/project or BPMN type prefixes so the underlying semantic concept name remains clear and consistent.
2. **Process Specific Scope (`process`):**  
   Prefixes the element's base name with the sanitized **Process name**:  
   `{BaseIRI}{SanitizedProcessName}_{BaseElementName}`  
   Use this when an element's meaning or identity belongs to a specific process diagram.
3. **Ontology Global Element Scope (`global`):**  
   Prefixes the element's base name with the sanitized **Project name**:  
   `{BaseIRI}{SanitizedProjectName}_{BaseElementName}`  
   Use this when an element represents a shared enterprise concept or reusable step across multiple processes.
4. **Drag-to-Canvas Reuse & Scope Toggling:**  
   Dragging an individual from the **Ontology Model Tree** onto the canvas places or moves the element in the active diagram, toggles its scope between `global` and `process` (propagating across linked annotations for that element), updates its computed IRI, and highlights other diagrams that share the element in the **Process Hierarchy**.

### Ontology Structure: Classes, Properties, and Individuals

When exporting to **RDF/XML (`.rdf`)** or **Turtle (`.ttl`)**—or viewing output in **Inspect RDF**—the studio structures your model into three standard OWL layers:

- **Ontology Classes (`owl:Class`):**
  - Core BPMN-OWL hierarchy classes: `Project`, `Process`, `BPMNElement`, `Participant` (with subclasses `Pool` and `Lane`), `Event` (`StartEvent`, `EndEvent`, `IntermediateCatchEvent`, `IntermediateThrowEvent`, `BoundaryEvent`), `Gateway` (`ExclusiveGateway`, `ParallelGateway`, `InclusiveGateway`), `FlowNode` (`Task`, `UserTask`, `ServiceTask`, `BusinessRuleTask`, `ScriptTask`, `ManualTask`), and `SequenceFlow`.
  - User-defined **Domain Ontology Classes** from the **Ontology Classes** inspector tab (e.g., `CustomerOrder`, `CreditAssessment`, `FulfillmentSchedule`, `RegionalTaxRule`).
- **Object & Annotation Properties (`owl:ObjectProperty`, `rdfs:label`, `rdfs:comment`):**
  - `hasProcess` (`Project` $\rightarrow$ `Process`)
  - `hasElement` (`Process` $\rightarrow$ `BPMNElement`)
  - `includesLane` (`Pool` $\rightarrow$ `Lane`)
  - `isAssignedTo` (`Participant` $\rightarrow$ `BPMNElement`)
  - `sourceRef` and `targetRef` (`SequenceFlow` $\rightarrow$ `FlowNode`)
  - `rdfs:label` and `rdfs:comment` annotations, plus any user-defined custom properties.
- **Named Individuals (`owl:NamedIndividual`):**
  - One individual for the **Project**, one for each **Process**, and individuals for **BPMN elements and participants** (pools, lanes, events, tasks, gateways, and sequence flows), typed with their BPMN/ontology classes and linked via object properties.

---

## 5. Keyboard Shortcuts

| Shortcut | Action | Notes |
| :--- | :--- | :--- |
| **`Ctrl + Z`** / **`Cmd + Z`** | Undo | Reverts the last diagram/annotation checkpoint on the active diagram |
| **`Ctrl + Y`** / **`Cmd + Shift + Z`** | Redo | Re-applies an undone checkpoint |
| **`Ctrl + C`** / **`Cmd + C`** | Copy | Copies the selected BPMN element and its semantic annotation |
| **`Ctrl + X`** / **`Cmd + X`** | Cut | Copies the selected element and removes it from the active diagram |
| **`Ctrl + V`** / **`Cmd + V`** | Paste | Pastes the clipboard element onto the active canvas |
| **`Delete`** / **`Backspace`** | Delete Element | Removes the selected element (and connected sequence flows) when not typing in a form field |

---

## 6. Sample Use Case: Participant Assignment & SPARQL Querying

A common enterprise modeling question is: **Which tasks are assigned to which resource (Lane or Pool)?**

### Step-by-Step Modeling in Enterprise Process Ontology Studio (`v4.1`)

1. **Create or Open a Process Diagram:**  
   Select an existing diagram (such as `Global Order-to-Cash (O2C)`) or click **`+ Diagram`** in the left panel to create a new process.
2. **Add a Participant (Pool) and Lanes:**  
   - Open the **`•••`** Add Anything menu from the canvas palette (or context pad) and add a **Participant (Pool)**—for example, `Order Fulfillment Pool` (or use `bpmn-js` pool/lane tools on the canvas).
   - Add lanes inside the pool—for example, `Credit Team Lane` and `ERP Operations Lane`—and label them clearly in the **Element & Semantics** inspector (`Label (RDFS:LABEL)`).
3. **Place or Assign Tasks Inside Lanes or Pools:**  
   - Place tasks (such as `Validate Global Credit` and `Schedule ERP Fulfillment`) inside specific lanes so each task belongs to a lane, or directly inside a pool if the pool has no lanes.
   - Select a pool, lane, or task to inspect its **Participant & Resource Object Properties** (`ex:includesLane` and `ex:isAssignedTo`) and **Element IRI Scope** (`Process Specific` vs. `Ontology Global Element`).
4. **Export OWL / RDF:**  
   - Click **`Export ▾`** $\rightarrow$ **`Export Turtle (.ttl)`** or **`Export OWL (.rdf)`** (or use **`Inspect RDF`** to preview and copy the generated graph).
5. **Load into a Triplestore / SPARQL Endpoint & Query:**  
   Load the exported `.ttl` or `.rdf` file into your RDF/OWL store (such as Protégé, Apache Jena Fuseki, GraphDB, or Oxigraph) and run a SPARQL query to retrieve pools, lanes, and assigned tasks.

### Example SPARQL Query: Pool, Lane, and Task Assignments

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX ex: <http://ea-playground.org/ontology/enterprise-process#>

SELECT DISTINCT ?poolLabel ?laneLabel ?taskLabel ?taskType ?pool ?lane ?task
WHERE {
  ?taskType rdfs:subClassOf ex:Task .
  ?task rdf:type ?taskType .

  {
    ?pool rdf:type ex:Pool ;
          ex:includesLane ?lane .
    ?lane rdf:type ex:Lane ;
          ex:isAssignedTo ?task .
  }
  UNION
  {
    ?pool rdf:type ex:Pool ;
          ex:isAssignedTo ?task .
  }

  OPTIONAL { ?pool rdfs:label ?poolLabel . }
  OPTIONAL { ?lane rdfs:label ?laneLabel . }
  OPTIONAL { ?task rdfs:label ?taskLabel . }
}
ORDER BY ?poolLabel ?laneLabel ?taskLabel
```

Here you may find the result in your RDF/OWL store:

![sparql-sample-result](img/userguide/4.1/sparql-sample-result.png)

---

## 7. Release History (`v1.0` to `v4.1`)

- **`v1.0` — Zero-Install Browser BPMN Canvas:** Introduced a single-file browser workbench built on `bpmn-js` for BPMN 2.0 modeling and SVG/PNG/XML export without local installation.
- **`v1.1` — Ergonomics & Themes:** Added quick-append element creation (`•••`) and **Light / Dark** theme support.
- **`v1.2` — Two-Way XML Visibility:** Added workspace view modes (`Diagram`, `Split`, `XML`) with live synchronization and XML-to-canvas updates.
- **`v2.0` — Semantic Model Tree & Metadata Inspector:** Organized diagram elements into a structured tree alongside a metadata and property inspector.
- **`v3.0` — Project Layer & Multi-Process Management:** Added project-level metadata, `.proj` JSON save/load, multi-process diagrams/groups, and an explicit enterprise ontology layer.
- **`v4.0` — Formal Rename, RDF/OWL Export & Instance Mapping:** Formally renamed the tool to **Enterprise Process Ontology Studio**, added OWL/RDF export and the **Inspect RDF** modal, introduced **Process vs. Global** IRI scopes, cross-process reuse highlights, drag-to-canvas reuse, and the **Edit** menu (Undo/Redo, Cut/Copy/Paste).
- **`v4.1` — Participant (Pool/Lane) Semantics & Dual RDF/Turtle Export:** Added participant (`Pool` / `Lane`) support, `includesLane` and `isAssignedTo` object properties and inspector readouts, normalized ontology document IRIs, and dual **RDF/XML (`.rdf`)** and **Turtle (`.ttl`)** export and preview support.

---

## 8. Welcome Contributions

Contributions, feedback, domain patterns, and ideas are very welcome! Whether you are experimenting with **BPMN 2.0**, **DMN**, **MES**, **OWL/RDF**, **SPARQL**, or **Executable Knowledge Architecture ($EKA$)** and **SKDL**, you can help by:

- **Sharing Real-World Modeling Scenarios:** Reporting edge cases in BPMN-to-OWL/RDF mapping, IRI naming, participant/lane assignments, or multi-process reuse.
- **Contributing Ontology & Query Patterns:** Sharing OWL class hierarchies, object/data property conventions, and SPARQL queries (such as resource assignments, gateway paths, or subprocess roll-ups).
- **Suggesting UX & Subprocess (`v5.0`) Ideas:** Providing feedback on canvas ergonomics, inspector workflows, or upcoming subprocess semantics planned for `v5.0`.

You can connect and follow updates via the **GitHub Repository** (`EA-PlayGround/process_modeling`), **SourceForge** (`bpmn-modeling-playground`), and **EKA resources** (`xiaoqi.com`).

---

Last updated at 2026-12-07