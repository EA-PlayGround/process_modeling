# Enterprise Process Ontology Studio (by Yasen)

[![BPMN 2.0 Compliant](https://img.shields.io/badge/Standard-OMG%20BPMN%202.0-blue.svg)](https://www.omg.org/spec/BPMN/2.0/)
[![Latest Version](https://img.shields.io/badge/Version-v4.2-emerald.svg)](https://github.com/EA-PlayGround/process_modeling/releases)
[![Powered by bpmn-js](https://img.shields.io/badge/Powered%20by-bpmn--js-orange.svg)](https://bpmn.io/toolkit/bpmn-js/)
[![Download Enterprise Process Ontology Studio](https://img.shields.io/sourceforge/dt/bpmn-modeling-playground.svg?label=SourceForge%20Downloads&color=blue)](https://sourceforge.net/projects/bpmn-modeling-playground/files/)

**Enterprise Process Ontology Studio** (`v4.2`) is a browser-based, single-file modeling and semantic architecture workbench for designing, inspecting, mapping, and exporting **OMG BPMN 2.0** process diagrams alongside a structured **OWL / RDF Ontology Model**[cite: 2, 5]. Built on [`bpmn-js`](https://github.com/bpmn-io/bpmn-js), it connects visual process modeling with **Executable Knowledge Architecture ($EKA$)**, the **Semantic Knowledge Development Lifecycle (SKDL)**, **DMN** decision logic, and **RDF / OWL** semantic standards[cite: 2, 5].

In **`v4.2`**, the studio introduces hierarchical BPMN subprocess modeling across two complementary mechanisms[cite: 2]:
- **Embedded SubProcesses (`bpmn:SubProcess`):** In-place `+` / `−` collapse and expand (`140×90` ↔ `380×220`) with context-scoped IRIs (`<baseIri><Scope>_SubProcess_<Name>`) under `ex:SubProcess ⊑ ex:Activity`[cite: 2].
- **Call Activities (`bpmn:CallActivity`):** Cross-diagram process reuse via a **🔗 Link** workflow (inspired by Camunda) that binds `calledElement` and emits `ex:callsProcess` to link directly to a target `ex:Process` individual[cite: 2, 3, 4].

---

## 🌐 Quick Access & Downloads

| Channel | Description | Link |
| :--- | :--- | :--- |
| **Latest Release (`v4.2`)** | Enterprise Process Ontology Studio with hierarchical subprocesses, Call Activity process linking, RDF/OWL export, and full Ontology Model Tree | [**SourceForge Files (`v4.2`)**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) |
| **Offline Download** | Self-contained HTML builds and release files on SourceForge | [**Download on SourceForge**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) |
| **GitHub Repository & Archive** | Active repository and archived prior versions in the `archive` subfolder | [**Repository Archive Folder**](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) |
| **GitHub Releases** | Official release tags, release notes, and source history | [**GitHub Releases**](https://github.com/EA-PlayGround/process_modeling/releases) |
| **Archived Versions** | Historical builds in the repository `archive` subfolder and SourceForge file downloads | - [**Archive Subfolder on GitHub**](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive)<br/>- [**SourceForge Files (`v4.0`, `v3.0`, `v2.0`, `v1.x`)**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) |

---

## ✨ What's New in `v4.2` & Core Capabilities

### 1. Hierarchical Subprocesses & Call Activities (*New in v4.2*)
- **In-Place SubProcess Expand / Collapse (`+` / `−`):** Toggle `bpmn:SubProcess` shapes between collapsed (`140×90`) and expanded (`380×220`) states directly on the canvas overlay, in the context pad, or in the **Element & Semantics** inspector while preserving `isExpanded` state, DI geometry, and undo/redo checkpoints[cite: 2].
- **Scoped Embedded SubProcess IRIs:** Automatically mints dedicated IRIs (`<baseIri><Scope>_SubProcess_<LocalName>`) for embedded subprocesses across **Process Specific** and **Ontology Global Element** scopes[cite: 2].
- **Call Activity (`bpmn:CallActivity`) & Cross-Process Linking (`🔗 Link`):** Add Call Activities from the `•••` catalog or drag-and-drop, then use **🔗 Link** (inspired by Camunda's modeling UX) in the context pad or inspector to connect to any process in the project, set `calledElement`, emit `ex:callsProcess`, highlight linked target diagrams in **Process Hierarchy**, and jump straight to the called process[cite: 2, 3, 4].

### 2. RDF / OWL Export & Full Ontology Model Structure
- **Full Ontology Model Structure:** Organizes process and semantic entities under a **Project Umbrella (`BPMN:PROJECT`)**, **Process Hierarchy** (process groups and diagrams), **Active Diagram Elements**, **Domain Ontology Classes**, and a collapsible **Ontology Model Tree** grouped by `SubProcess`, `CallActivity`, `Participant`, `Event`, `Gateway`, `FlowNode`, and `SequenceFlow`[cite: 2, 5].
- **RDF / Turtle & OWL Export:** Generates OWL/RDF/XML (`.rdf`) and Turtle (`.ttl`) graphs—including `ex:SubProcess`, `ex:CallActivity`, `ex:callsProcess`, `ex:includesLane`, and `ex:isAssignedTo`—complete with an in-app **Inspect RDF** modal and one-click copy support[cite: 2, 5].

### 3. Model-to-Ontology Instance Mapping & Cross-Process Reuse
- **IRI Scope & Label Synchronization:** Maps BPMN nodes, subprocesses, call activities, participants (pools/lanes), and sequence flows to OWL named individuals with **Process Specific** (`ProcessName_Element`) and **Ontology Global Element** (`ProjectName_Element`) scopes, live IRI previews, `RDFS:LABEL` synchronization, `RDFS:COMMENT` notes, assigned domain ontology classes, and custom object/data properties[cite: 2, 5].
- **Reuse & Cross-Process Highlighting:** Drag existing elements from the **Ontology Model Tree** onto a canvas to reuse them across processes, toggle scope between Process and Global, highlight active elements in both lists/trees, and outline other processes in **Process Hierarchy** that reuse or are linked by the selected element[cite: 2, 5].

### 4. Studio UI, Menus, Editing Workflows & BPMN 2.0 Compliance
- **Top Menu Bar:** Organized **File**, **Edit**, **Export**, **View**, and **Help** menus with **Undo** (`Ctrl/Cmd+Z`), **Redo** (`Ctrl/Cmd+Y` / `Ctrl/Cmd+Shift+Z`), **Copy** (`Ctrl/Cmd+C`), **Cut** (`Ctrl/Cmd+X`), **Paste** (`Ctrl/Cmd+V`), project `.proj.json` save/open, SVG/PNG/RDF/TTL exports, canvas zoom/fit controls, **Diagram / Ontology / Split** modes, resizable split panels, and **Dark / Light** theming[cite: 2, 5].
- **Strict OMG BPMN 2.0 Specification Compliance:** Model Start, Intermediate, Boundary, and End Events; User, Service, Business Rule, Send, Receive, Manual, and Script Tasks; SubProcesses and Call Activities; Exclusive, Parallel, Inclusive, Event-Based, and Complex Gateways; Pools/Lanes, Sequence Flows, Data Objects, and Data Stores with standards-compliant BPMN 2.0 and `DI` XML serialization[cite: 2, 5].

---

## 🧭 Full Development Journey: From `v1.0` to `v4.2`

Reaching **`v4.2`** followed a deliberate progression from a lightweight visual diagrammer to a hierarchical semantic process ontology studio[cite: 2, 5]:

1. **`v1.0` — Zero-Install Visual Canvas:** Started with a single-file browser workbench powered by `bpmn-js` so process modelers could draw BPMN 2.0 diagrams and export `.bpmn`, `.svg`, and `.png` artifacts without local desktop installation[cite: 5].
2. **`v1.1` — Modeling Ergonomics & Themes:** Added faster flow construction through the searchable **`•••` / `A` Quick-Append** workflow and introduced **Light / Dark** canvas styling for workshops and extended modeling sessions[cite: 5].
3. **`v1.2` — Two-Way XML & Canvas Visibility:** Introduced **`Diagram` / `Split` / `XML`** workspace views with live synchronization and `Ctrl/Cmd+Enter` XML-to-canvas updates so modelers could inspect and edit underlying BPMN 2.0 XML directly[cite: 5].
4. **`v2.0` — Semantic Model Tree & Metadata Inspector:** Lifted visual shapes into typed model entries with a collapsible left-hand semantic tree, right-hand metadata/properties inspector, and overwrite safeguards[cite: 5].
5. **`v3.0` — Project Layer, Multi-Process Tabs & Enterprise Ontology Backbone:** Introduced a top-level **Project** scope, JSON `.proj` project serialization, multi-process management, and an explicit **Enterprise Ontology** anchor linking diagrams to shared domain concepts[cite: 5].
6. **`v4.0` — RDF/OWL Export, Full Ontology Model & Instance Mapping:** Formally renamed the tool to **Enterprise Process Ontology Studio**, added **RDF / OWL** export and inspection, built out the full **Ontology Model Tree** and **Domain Ontology Classes** structure, added the **Edit** menu with full undo/redo/clipboard workflows, and implemented **instance-to-ontology mapping** with **Process vs. Global** IRI scope transitions and cross-process reuse highlighting[cite: 5].
7. **`v4.2` — Hierarchical Subprocesses & Call Activity Process Linking:** Added in-place `+` / `−` **SubProcess** expansion/collapse with context-scoped SubProcess IRIs (`ex:SubProcess`), plus **Call Activity** (`ex:CallActivity`) with a Camunda-inspired **🔗 Link** workflow that binds `calledElement` and emits `ex:callsProcess` to link reusable processes across diagrams[cite: 2, 3, 4].

---

## 🔗 Full Mapping to EKA & SKDL

**Enterprise Process Ontology Studio** (`v4.2`) operationalizes [**Executable Knowledge Architecture ($EKA = (K, R, \Theta, \Phi, \Gamma)$)**](https://xiaoqi.com) and the **Semantic Knowledge Development Lifecycle (SKDL)** by treating BPMN models, hierarchical subprocesses, and ontology individuals as connected layers rather than isolated drawings[cite: 2, 5].

### Mapping to the EKA Tuple: $EKA = (K, R, \Theta, \Phi, \Gamma)$

| EKA Component | Role in EKA | How `v4.2` Maps to It |
| :--- | :--- | :--- |
| **$K$ — Knowledge** | Structured domain concepts, entities, axioms, and semantic definitions | **Project Umbrella (`BPMN:PROJECT`)**, **Domain Ontology Classes**, `ex:SubProcess` / `ex:CallActivity` class axioms, `RDFS:LABEL`, `RDFS:COMMENT`, custom object/data properties, and OWL/RDF individual definitions. |
| **$R$ — Relationships & Reasoning** | Explicit structural/semantic relations, shared references, and inference readiness | Sequence flows, `ex:callsProcess` links from Call Activities to target processes, cross-process element reuse, **Process vs. Global** IRI scope transitions (`ProcessName_Element` $\leftrightarrow$ `ProjectName_Element`), process-reuse border highlights, and exported RDF/OWL triples. |
| **$\Theta$ — Triggers & Rules** | Events, conditions, gateways, and decision logic activating behavior | Start/intermediate/boundary/end events, exclusive/inclusive/parallel gateways, conditional branches, and business rule tasks mapped to domain classes (`RegionalTaxRule`, `CreditAssessment`, etc.). |
| **$\Phi$ — Execution** | Operational process orchestration and machine-consumable workflow/ontology outputs | Executable/orchestration BPMN process definitions, hierarchical subprocesses and call activities, multi-diagram process hierarchy, and standards-compliant BPMN XML + OWL/RDF exports. |
| **$\Gamma$ — Governance** | Scope boundaries, naming consistency, standards compliance, and change control | Project namespace/IRI governance, process group organization, IRI scope distinction between local process elements, embedded subprocesses, call activities, and global ontology elements, undo/redo checkpoints, and `.proj` persistence. |

[cite: 2, 5]

### Mapping Across the 7-Stage SKDL Progression

1. **Conceptual Modeling & Capture:** Authoring process groups, diagrams, subprocesses, call activities, events, tasks, gateways, and flows across the modeling canvas and **Process Hierarchy**[cite: 2, 5].
2. **Semantic Description & Typing:** Enriching BPMN elements with `RDFS:LABEL`, `RDFS:COMMENT`, core BPMN-OWL classes (`ex:SubProcess`, `ex:CallActivity`, etc.), and custom properties in the **Element & Semantics** inspector[cite: 2, 5].
3. **Knowledge Reuse & Enterprise Alignment:** Linking `bpmn:CallActivity` to target processes via **🔗 Link** (`ex:callsProcess`), promoting shared elements from **Process Specific** to **Ontology Global Element** (`ProjectName_Element`), dragging reusable elements into other processes, and seeing cross-process reuse indicators[cite: 2, 3, 4, 5].
4. **Architectural Governance ($\Gamma$):** Structuring models under the **Project Umbrella** and **Process Hierarchy** with consistent base IRIs, project files (`.proj.json`), and edit history (**Undo / Redo**)[cite: 2, 5].
5. **Validation & Integrity:** Maintaining consistent element IDs, labels, IRI formatting, subprocess expand/collapse geometry, and synchronized diagram XML and ontology annotations across edits[cite: 2, 5].
6. **Semantic Reasoning ($R$):** Exporting OWL/RDF (`.rdf`) and Turtle (`.ttl`) and inspecting generated RDF triples to support ontology inspection, querying, and downstream semantic reasoning[cite: 2, 5].
7. **Executable Knowledge ($\Theta, \Phi$):** Connecting process triggers, decision gateways, subprocess invocations, and domain entities toward rule-driven and machine-executable knowledge architectures[cite: 2, 5].

---

## 🏗️ Positioning Across BPMN, DMN, and MES

| Layer / Standard | Primary Concern | How `v4.2` Connects & Enables It |
| :--- | :--- | :--- |
| **BPMN 2.0** *(Orchestration & Flow)* | End-to-end activity sequencing, hierarchical subprocesses, reusable call activities, events, gateways, and multi-process structure | Provides the primary visual canvas, element palette, `+` / `−` subprocess toggle, `🔗 Link` process binder, active element list, and BPMN XML serialization. |
| **OWL / RDF** *(Semantic Knowledge Layer)* | Formal classes, named individuals, annotations, and graph interoperability | Maps BPMN elements, subprocesses, and call activities to ontology classes, computed IRIs (`ex:callsProcess`, scoped subprocess IRIs), and exported Turtle/RDF graphs. |
| **DMN** *(Decision Logic & Rules)* | Declarative rules, decision tables, and decision evaluation | Grounds gateways and business rule tasks in domain ontology classes and semantic notes for downstream rule modeling. |
| **MES** *(Operational & Shop-Floor Execution)* | Work execution, resource/event tracking, and operational handoffs | Connects high-level enterprise and regional processes to reusable subprocesses, called processes, semantic entities, and structured execution flows. |

[cite: 2, 5]

---

## 🔮 Forecast & Next Releases (`v5.0` & Learning BPMN)

### `v5.0` Forecast — Nested Subprocess Contents & DMN Logic Integration
Building directly on `v4.2`'s collapsed/expanded `bpmn:SubProcess` and `bpmn:CallActivity` foundations, **`v5.0`** focuses on deeper hierarchical authoring and decision integration[cite: 2]:
- **Authoring Inside Expanded Subprocesses:** Dropping, nesting, and connecting child tasks, events, gateways, and sequence flows directly inside expanded `bpmn:SubProcess` containers while preserving parent-child containment in both BPMN DI and exported RDF/OWL graphs[cite: 2].
- **DMN Decision Logic Integration:** Connecting business rule tasks and decision gateways to decision models/tables so semantic decision logic works alongside BPMN orchestration and OWL individuals[cite: 2, 5].
- **Hierarchical RDF / OWL Roll-Up & Querying:** Enriching parent-child containment (`ex:hasSubElement` / `ex:hasElement`), subprocess boundary events, and multi-hop `ex:callsProcess` chains for richer semantic reasoning[cite: 2, 5].

### Future Releases & Ongoing BPMN Learning Path
As we continue learning BPMN 2.0 deeply and evolving the studio beyond `v5.0`, planned learning and capability milestones include[cite: 5]:
- **BPMN Learning & Pattern Library:** Exploring richer BPMN 2.0 constructs—such as pools/lanes, message flows, signal/timer/error/escalation events, data associations, and compensation flows—and turning lessons learned into practical starter templates[cite: 5].
- **Interactive Reuse & Dependency Visualization:** Making cross-process element usage, `ex:callsProcess` call graphs, and global ontology dependencies even easier to trace across large multi-diagram architectures[cite: 2, 5].
- **Richer RDF / JSON-LD & DMN Integration:** Expanding semantic export options and structured hooks for decision logic (**DMN**) and execution-oriented workflows[cite: 2, 5].

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| **`Ctrl + Z` / `Cmd + Z`** | Undo last diagram/annotation edit |
| **`Ctrl + Y` / `Cmd + Shift + Z`** | Redo edit |
| **`Ctrl + C` / `Cmd + C`** | Copy selected element |
| **`Ctrl + X` / `Cmd + X`** | Cut selected element |
| **`Ctrl + V` / `Cmd + V`** | Paste copied element |
| **`Delete` / `Backspace`** | Delete selected element |

[cite: 5]

---

## 🚀 Offline & Local Usage

**Enterprise Process Ontology Studio** (`v4.2`) runs as a self-contained HTML application[cite: 2, 5]:

1. Download the release package from [**SourceForge Files**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) or inspect archived builds in the [**GitHub Archive Folder**](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive)[cite: 5].
2. Open the `.html` file in a modern browser (Chrome, Edge, Firefox, Safari) to model processes, toggle subprocesses, link call activities, edit ontology mappings, inspect RDF, and save `.proj.json`, `.rdf`, `.ttl`, `.svg`, or `.png` files[cite: 2, 5].

---

## 🙏 Acknowledgments

- **Camunda:** Special thanks to [Camunda](https://camunda.com/)—the **"Link"** concept and workflow for connecting a Call Activity directly to a target process is leveraged from Camunda's BPMN modeling tool[cite: 3, 4].
- **bpmn.io:** Powered by the open-source `bpmn-js` toolkit[cite: 2, 4, 5].

---

## 🤝 Contributing & Resources

- **Repository & Archive:** [EA-PlayGround / Process Modeling](https://github.com/EA-PlayGround/process_modeling) and [BPMN Modeling Tool Archive](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive)[cite: 5]
- **SourceForge Downloads:** [BPMN Modeling Playground on SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/files/)[cite: 5]
- **EKA & Ontology Resources:** [xiaoqi.com](https://xiaoqi.com) and [Mastering Ontology Engineering with Protégé and Pizza.owl](https://github.com/yasenstar/protege_pizza)[cite: 5]

---

Last updated at 2026-12-10