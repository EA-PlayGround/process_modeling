# Enterprise Process Ontology Studio (by Yasen)

[![BPMN 2.0 Compliant](https://img.shields.io/badge/Standard-OMG%20BPMN%202.0-blue.svg)](https://www.omg.org/spec/BPMN/2.0/)
[![Latest Version](https://img.shields.io/badge/Version-v4.0-emerald.svg)](https://github.com/EA-PlayGround/process_modeling/releases/tag/BPMN-modeling-playground-4.0)
[![Powered by bpmn-js](https://img.shields.io/badge/Powered%20by-bpmn--js-orange.svg)](https://bpmn.io/toolkit/bpmn-js/)
[![Download Enterprise Process Ontology Studio](https://img.shields.io/sourceforge/dt/bpmn-modeling-playground.svg?label=SourceForge%20Downloads&color=blue)](https://sourceforge.net/projects/bpmn-modeling-playground/files/)

**Enterprise Process Ontology Studio** (`v4.0`) is a browser-based, single-file modeling and semantic architecture workbench for designing, inspecting, mapping, and exporting **OMG BPMN 2.0** process diagrams alongside a structured **OWL / RDF Ontology Model**. Built on [`bpmn-js`](https://github.com/bpmn-io/bpmn-js), it connects visual process modeling with **Executable Knowledge Architecture ($EKA$)**, the **Semantic Knowledge Development Lifecycle (SKDL)**, **DMN** decision logic, and **RDF / OWL** semantic standards.

---

## 🌐 Quick Access & Downloads

| Channel | Description | Link |
| :--- | :--- | :--- |
| **Latest Release (`v4.0`)** | Enterprise Process Ontology Studio with RDF/OWL export, full Ontology Model Tree, and instance-to-ontology mapping | [**SourceForge Files (`v4.0`)**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) |
| **Offline Download** | Self-contained HTML builds and release files on SourceForge | [**Download on SourceForge**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) |
| **GitHub Repository & Archive** | Active repository and archived prior versions in the `archive` subfolder | [**Repository Archive Folder**](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) |
| **GitHub Releases** | Official release tags, release notes, and source history | [**GitHub Releases**](https://github.com/EA-PlayGround/process_modeling/releases) |
| **Archived Versions** | Historical builds in the repository `archive` subfolder and SourceForge file downloads | - [**Archive Subfolder on GitHub**](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive)<br/>- [**SourceForge Files (`v3.0`, `v2.0`, `v1.x`)**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) |

---

## ✨ Key Features in `v4.0`

### 1. RDF / OWL Export & Full Ontology Model Structure (*New in v4.0*)
- **Full Ontology Model Structure:** Organizes process and semantic entities under a **Project Umbrella (`BPMN:PROJECT`)**, **Process Hierarchy** (process groups and diagrams), **Active Diagram Elements**, **Domain Ontology Classes**, and a collapsible **Ontology Model Tree** grouped by `Event`, `Gateway`, `FlowNode`, and `SequenceFlow`.
- **RDF / Turtle & OWL Export:** Generates OWL/RDF Turtle (`.ttl` / `.rdf`) representations from project metadata, domain classes, and element annotations, complete with an in-app **Inspect RDF** modal and one-click copy support.

### 2. Model-to-Ontology Instance Mapping & Cross-Process Reuse (*New in v4.0*)
- **IRI Scope & Label Synchronization:** Maps BPMN nodes and sequence flows to OWL named individuals with **Process Specific** (`ProcessName_Element`) and **Ontology Global Element** (`ProjectName_Element`) scopes, live IRI previews, `RDFS:LABEL` synchronization, `RDFS:COMMENT` notes, assigned domain ontology classes, and custom object/data properties.
- **Reuse & Cross-Process Highlighting:** Drag existing elements from the **Ontology Model Tree** onto a canvas to reuse them across processes, toggle scope between Process and Global, highlight active elements in both lists/trees, and outline other processes in **Process Hierarchy** that reuse the selected element.

### 3. Enhanced Studio UI, Menus & Editing Workflows (*New in v4.0*)
- **Top Menu Bar:** Organized **File**, **Edit**, **Export**, **View**, and **Help** menus with **Undo** (`Ctrl/Cmd+Z`), **Redo** (`Ctrl/Cmd+Y` / `Ctrl/Cmd+Shift+Z`), **Copy** (`Ctrl/Cmd+C`), **Cut** (`Ctrl/Cmd+X`), **Paste** (`Ctrl/Cmd+V`), project `.proj` save/open, SVG/PNG/OWL exports, canvas zoom/fit controls, **Diagram / Ontology / Split** modes, resizable split panels, and **Dark / Light** theming.

### 4. Strict OMG BPMN 2.0 Specification Compliance
- **Complete Element & Event Palette:** Model Start, Intermediate, Boundary, and End Events; User, Service, Business Rule, Send, Receive, Manual, and Script Tasks; Exclusive, Parallel, Inclusive, Event-Based, and Complex Gateways; Sequence Flows, Data Objects, and Data Stores.
- **Standards-Compliant Serialization:** Preserves clean OMG BPMN 2.0 and `BPMNDiagram` / `DI` XML definitions across diagrams and exports.

---

## 🧭 Full Development Journey: From `v1.0` to `v4.0`

Reaching **`v4.0`** followed a deliberate progression from a lightweight visual diagrammer to a semantic process ontology studio:

1. **`v1.0` — Zero-Install Visual Canvas:** Started with a single-file browser workbench powered by `bpmn-js` so process modelers could draw BPMN 2.0 diagrams and export `.bpmn`, `.svg`, and `.png` artifacts without local desktop installation.
2. **`v1.1` — Modeling Ergonomics & Themes:** Added faster flow construction through the searchable **`•••` / `A` Quick-Append** workflow and introduced **Light / Dark** canvas styling for workshops and extended modeling sessions.
3. **`v1.2` — Two-Way XML & Canvas Visibility:** Introduced **`Diagram` / `Split` / `XML`** workspace views with live synchronization and `Ctrl/Cmd+Enter` XML-to-canvas updates so modelers could inspect and edit underlying BPMN 2.0 XML directly.
4. **`v2.0` — Semantic Model Tree & Metadata Inspector:** Lifted visual shapes into typed model entries with a collapsible left-hand semantic tree, right-hand metadata/properties inspector, and overwrite safeguards.
5. **`v3.0` — Project Layer, Multi-Process Tabs & Enterprise Ontology Backbone:** Introduced a top-level **Project** scope, JSON `.proj` project serialization, multi-process management, and an explicit **Enterprise Ontology** anchor linking diagrams to shared domain concepts.
6. **`v4.0` — RDF/OWL Export, Full Ontology Model & Instance Mapping:** Formally renamed the tool to **Enterprise Process Ontology Studio**, added **RDF / OWL** export and inspection, built out the full **Ontology Model Tree** and **Domain Ontology Classes** structure, added the **Edit** menu with full undo/redo/clipboard workflows, and implemented **instance-to-ontology mapping** with **Process vs. Global** IRI scope transitions and cross-process reuse highlighting.

---

## 🔗 Full Mapping to EKA & SKDL

**Enterprise Process Ontology Studio** (`v4.0`) operationalizes [**Executable Knowledge Architecture ($EKA = (K, R, \Theta, \Phi, \Gamma)$)**](https://xiaoqi.com) and the **Semantic Knowledge Development Lifecycle (SKDL)** by treating BPMN models and ontology individuals as connected layers rather than isolated drawings.

### Mapping to the EKA Tuple: $EKA = (K, R, \Theta, \Phi, \Gamma)$

| EKA Component | Role in EKA | How `v4.0` Maps to It |
| :--- | :--- | :--- |
| **$K$ — Knowledge** | Structured domain concepts, entities, axioms, and semantic definitions | **Project Umbrella (`BPMN:PROJECT`)**, **Domain Ontology Classes**, `RDFS:LABEL`, `RDFS:COMMENT`, custom object/data properties, and OWL/RDF individual definitions. |
| **$R$ — Relationships & Reasoning** | Explicit structural/semantic relations, shared references, and inference readiness | Sequence flows, cross-process element reuse, **Process vs. Global** IRI scope transitions (`ProcessName_Element` $\leftrightarrow$ `ProjectName_Element`), process-reuse border highlights, and exported RDF/OWL triples. |
| **$\Theta$ — Triggers & Rules** | Events, conditions, gateways, and decision logic activating behavior | Start/intermediate/boundary/end events, exclusive/inclusive/parallel gateways, conditional branches, and business rule tasks mapped to domain classes (`RegionalTaxRule`, `CreditAssessment`, etc.). |
| **$\Phi$ — Execution** | Operational process orchestration and machine-consumable workflow/ontology outputs | Executable/orchestration BPMN process definitions, multi-diagram process hierarchy, and standards-compliant BPMN XML + OWL/RDF exports. |
| **$\Gamma$ — Governance** | Scope boundaries, naming consistency, standards compliance, and change control | Project namespace/IRI governance, process group organization, IRI scope distinction between local process elements and global ontology elements, undo/redo checkpoints, and `.proj` persistence. |

### Mapping Across the 7-Stage SKDL Progression

1. **Conceptual Modeling & Capture:** Authoring process groups, diagrams, events, tasks, gateways, and flows across the modeling canvas and **Process Hierarchy**.
2. **Semantic Description & Typing:** Enriching BPMN elements with `RDFS:LABEL`, `RDFS:COMMENT`, core BPMN-OWL classes, and custom properties in the **Element & Semantics** inspector.
3. **Knowledge Reuse & Enterprise Alignment:** Promoting shared elements from **Process Specific** to **Ontology Global Element** (`ProjectName_Element`), dragging reusable elements into other processes, and seeing cross-process reuse indicators.
4. **Architectural Governance ($\Gamma$):** Structuring models under the **Project Umbrella** and **Process Hierarchy** with consistent base IRIs, project files (`.proj.json`), and edit history (**Undo / Redo**).
5. **Validation & Integrity:** Maintaining consistent element IDs, labels, IRI formatting, and synchronized diagram XML and ontology annotations across edits.
6. **Semantic Reasoning ($R$):** Exporting OWL/Turtle (`.ttl` / `.rdf`) and inspecting generated RDF triples to support ontology inspection, querying, and downstream semantic reasoning.
7. **Executable Knowledge ($\Theta, \Phi$):** Connecting process triggers, decision gateways, and domain entities toward rule-driven and machine-executable knowledge architectures.

---

## 🏗️ Positioning Across BPMN, DMN, and MES

| Layer / Standard | Primary Concern | How `v4.0` Connects & Enables It |
| :--- | :--- | :--- |
| **BPMN 2.0** *(Orchestration & Flow)* | End-to-end activity sequencing, events, gateways, and multi-process structure | Provides the primary visual canvas, element palette, active element list, and BPMN XML serialization. |
| **OWL / RDF** *(Semantic Knowledge Layer)* | Formal classes, named individuals, annotations, and graph interoperability | Maps BPMN elements to ontology classes, computed IRIs, and exported Turtle/RDF graphs. |
| **DMN** *(Decision Logic & Rules)* | Declarative rules, decision tables, and decision evaluation | Grounds gateways and business rule tasks in domain ontology classes and semantic notes for downstream rule modeling. |
| **MES** *(Operational & Shop-Floor Execution)* | Work execution, resource/event tracking, and operational handoffs | Connects high-level enterprise and regional processes to reusable semantic entities and structured execution flows. |

---

## 🔮 Forecast & Next Releases (`v5.0` & Learning BPMN)

### `v5.0` Forecast — Subprocess Architecture & Semantics
The primary focus for **`v5.0`** is investigating and integrating **BPMN Subprocesses** into the studio:
- **Subprocess Modeling & Nesting:** Supporting expanded/collapsed embedded subprocesses and call activities on the canvas without breaking element selection, deletion, undo/redo, or active element trees.
- **Scoped vs. Global IRI Resolution Inside Subprocesses:** Determining how local names and IRIs behave inside nested subprocess boundaries (e.g., `ProcessName_SubProcess_Element` vs. `ProjectName_Element`) and how elements inside a subprocess are promoted to global scope or reused across diagrams.
- **Hierarchical RDF / OWL Roll-Up:** Representing subprocess containment, boundary events, and parent-child relationships cleanly in exported RDF/OWL graphs.

### Future Releases & Ongoing BPMN Learning Path
As we continue learning BPMN 2.0 deeply and evolving the studio beyond `v5.0`, planned learning and capability milestones include:
- **BPMN Learning & Pattern Library:** Exploring richer BPMN 2.0 constructs—such as pools/lanes, message flows, signal/timer/error/escalation events, data associations, and compensation flows—and turning lessons learned into practical starter templates.
- **Interactive Reuse & Dependency Visualization:** Making cross-process element usage and global ontology dependencies even easier to trace across large multi-diagram architectures.
- **Richer RDF / JSON-LD & DMN Integration:** Expanding semantic export options and preparing structured hooks for decision logic (**DMN**) and execution-oriented workflows.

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

---

## 🚀 Offline & Local Usage

**Enterprise Process Ontology Studio** (`v4.0`) runs as a self-contained HTML application:

1. Download the release package from [**SourceForge Files**](https://sourceforge.net/projects/bpmn-modeling-playground/files/) or inspect archived builds in the [**GitHub Archive Folder**](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive).
2. Open the `.html` file in a modern browser (Chrome, Edge, Firefox, Safari) to model processes, edit ontology mappings, inspect RDF, and save `.proj.json`, `.ttl`, `.svg`, or `.png` files.

---

## 🤝 Contributing & Resources

- **Repository & Archive:** [EA-PlayGround / Process Modeling](https://github.com/EA-PlayGround/process_modeling) and [BPMN Modeling Tool Archive](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive)
- **SourceForge Downloads:** [BPMN Modeling Playground on SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/files/)
- **EKA & Ontology Resources:** [xiaoqi.com](https://xiaoqi.com) and [Mastering Ontology Engineering with Protégé and Pizza.owl](https://github.com/yasenstar/protege_pizza)

---

Last updated at 2026-12-06