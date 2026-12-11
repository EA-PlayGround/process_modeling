# Mini BPMN Modeling Playground / Enterprise Process Ontology Studio (by Yasen)

[![BPMN 2.0 Compliant](https://img.shields.io/badge/Standard-OMG%20BPMN%202.0-blue.svg)](https://www.omg.org/spec/BPMN/2.0/)
[![Latest Version](https://img.shields.io/badge/Version-v3.0-emerald.svg)](https://github.com/EA-PlayGround/process_modeling/releases/tag/BPMN-modeling-playground-3.0)
[![Powered by bpmn-js](https://img.shields.io/badge/Powered%20by-bpmn--js-orange.svg)](https://bpmn.io/toolkit/bpmn-js/)
[![Download Mini BPMN Modeling Playground](https://img.shields.io/sourceforge/dt/bpmn-modeling-playground.svg?label=SourceForge%20Downloads&color=blue)](https://sourceforge.net/projects/bpmn-modeling-playground/)

A lightweight, zero-install, single-page web application for designing, inspecting, and exporting **OMG BPMN 2.0** diagrams—now evolved in **v3.0** into **Enterprise Process Ontology Studio**, a **project-scoped, multi-process modeling environment** anchored by an **Enterprise Ontology** foundation. Built on the open-source [`bpmn-js`](https://github.com/bpmn-io/bpmn-js) toolkit, this tool bridges traditional visual process modeling with **Executable Knowledge Architecture (EKA)**, the **Semantic Knowledge Development Lifecycle (SKDL)**, **DMN** decision logic, and **RDF** semantic standards.

---

## 🌐 Quick Access & Downloads

| Channel | Description | Link |
| :--- | :--- | :--- |
| **Live Web App (v3.0, latest)** | Project-scoped, multi-process studio with Enterprise Ontology structure | [**Launch v3.0 Online**](https://sourceforge.net/projects/bpmn-modeling-playground/files/BPMN-modeling-playground-3.0/Enterprise_Process_Ontology_Studio_v3_0.html/download) |
| **Offline Download** | Self-contained HTML releases & community ratings on SourceForge | [**Download on SourceForge**](https://sourceforge.net/projects/bpmn-modeling-playground/) |
| **GitHub Releases** | Official release tags, release notes, and source history | [**GitHub Releases**](https://github.com/EA-PlayGround/process_modeling/releases) |
| **Previous Releases** | Archived versions for reference (`v2.0`, `v1.2`, `v1.1`, `v1.0`) | - [**Launch v2.0**](https://sourceforge.net/projects/bpmn-modeling-playground/files/BPMN-modeling-playground-2.0/mini_bpmn_modeling_playground_v2_0.html/download)<br/>- [**Launch v1.2**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/mini_bpmn_modeling_playground_by_yasen-v1.2.html)<br/>- [**Launch v1.1**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/archive/mini_bpmn_modeling_playground_by_yasen-v1.1.html)<br/>- [**Launch v1.0**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/archive/mini_bpmn_modeling_playground_by_yasen-v1.0.html) |

---

## ✨ Key Features

### 1. Enterprise Ontology as the Semantic Backbone (*New in v3.0*)
- **Enterprise Ontology Anchor:** Connects BPMN processes, tasks, roles, capabilities, and domain entities to a shared **Enterprise Ontology** layer—preventing process diagrams from existing as isolated visual flowcharts.
- **From Static Diagrams to Executable Ontology:** Lifts visual shapes into typed semantic entities ($K$) and flow/message/data connections into explicit relationships ($R$), giving practitioners a structured foundation that drives downstream **DMN** rule modeling and machine-executable workflows without vocabulary drift.

### 2. Project Layer & Standard JSON `.proj` Format (*New in v3.0*)
- **Top-Level `Project` Scope:** Introduces a cohesive **Project** abstraction above individual processes and diagrams, establishing clear project identity, metadata, governance boundaries, and shared semantic context.
- **Standard JSON `.proj` Serialization:** Persists project state, multi-process definitions, and enterprise ontology metadata in a clean, human-readable **JSON** `.proj` format—easy to inspect, version-control in Git, and parse programmatically, with active research toward direct **RDF** triple/graph interpretation.

### 3. Multi-Process Tab Bar (*New in v3.0*)
- **Seamless Multi-Process Switching:** Create, rename, switch between, and manage multiple BPMN processes within a single active project via an interactive **process tab bar**.
- **Isolated Canvas & Synchronized State:** Each process tab preserves its own diagram viewport, selection state, undo/redo history, and standard BPMN 2.0 XML while staying linked to the active `.proj` project and Enterprise Ontology context.

### 4. Strict OMG BPMN 2.0 Specification Compliance
- **Complete Element & Event Palette:** Model Start, Intermediate (Catch/Throw), Boundary (Interrupting & Non-Interrupting), and End Events across Message, Timer, Conditional, Link, Signal, Error, Escalation, Compensation, Cancel, and Terminate definitions.
- **Activities, Gateways & Swimlanes:** Full support for User, Service, Send, Receive, Manual, Business Rule, and Script Tasks; Expanded/Collapsed Sub-Processes and Call Activities; Exclusive (`XOR`), Parallel (`AND`), Inclusive (`OR`), Event-Based, and Complex Gateways; Pools, Lanes, Data Objects, Data Stores, and Annotations.
- **Pure Standards Serialization:** Exports clean `http://www.omg.org/spec/BPMN/20100524/MODEL` and `DI` XML files portable across all BPMN 2.0 tools and execution engines (Camunda, Flowable, Zeebe, etc.).

### 5. Semantic Model Tree (`BPMNElement` Ontology View — *Introduced in v2.0, Enhanced in v3.0*)
- **Ontological Hierarchy:** Inspect active model instances in a collapsible left-hand Model Tree rooted at `BPMNElement` (`owl:Thing`), automatically organized into Event, Activity, Gateway, Swimlane, Artifact & Data, and ConnectingObject branches across process tabs.
- **Live Filtering & Navigation:** Filter elements by label, ID, or BPMN class name, and click any node in the tree to select it and center it on the modeling canvas.

### 6. Element Metadata & Properties Inspector (*Introduced in v2.0*)
- **Live Attribute Editing:** Inspect and edit **Element ID** (with XML NCName and uniqueness validation), **Name / Label**, and standard `<bpmn:documentation>` annotations in the collapsible right-hand **Metadata** panel.
- **Context-Aware Properties & Lineage:** Automatically surfaces type-specific settings—including `isExecutable` for Processes, `conditionExpression` for Sequence Flows, `cancelActivity` for Boundary Events, and event trigger definitions—alongside the element's RDF/Ontology class lineage.

### 7. Searchable Quick-Append Menu (`•••` / Shortcut `A`) & Two-Way XML (`Diagram` / `Split` / `XML`)
- **Keyboard-Driven Modeling:** Press **`A`** (or click **`•••`**) on any selected element to filter and append connected flow nodes or attach boundary events.
- **Real-Time Two-Way XML Sync:** Switch between **`Diagram`**, **`Split`**, and **`XML`** views with live diagram-to-XML synchronization and direct XML-to-canvas rendering (`Ctrl+Enter` / `Cmd+Enter`).
- **Overwrite-Safe File Management & Multi-Format Export:** Supports `.proj` project files, `.bpmn`/`.xml` imports/exports, overwrite confirmation dialogs, and high-DPI `.svg` / `.png` exports.

---

## 🧭 Evolution Journey: From v1.0 to v3.0

| Version | Milestone Focus | Key Capabilities Introduced | Architectural Significance |
| :--- | :--- | :--- | :--- |
| **v1.0** | Zero-Install Visual Canvas | Core `bpmn-js` browser canvas, BPMN 2.0 palette, `.bpmn`/`.svg`/`.png` export | Eliminated desktop installation friction for rapid BPMN 2.0 diagramming. |
| **v1.1** | Modeling Ergonomics | Searchable **`•••` / `A` Quick-Append** menu, Light/Dark canvas themes | Accelerated keyboard-driven flow construction and workshop usability. |
| **v1.2** | Two-Way Code & Diagram Sync | **`Diagram` / `Split` / `XML`** live views, XML formatting & `Ctrl+Enter` apply | Bridged visual modeling with transparent inspection of OMG BPMN 2.0 XML. |
| **v2.0** | Semantic Model Inspection | **`BPMNElement` Semantic Model Tree**, **Metadata & Ontology Lineage Inspector**, overwrite protection | Lifted visual shapes into typed semantic entities with explicit ontology class lineage. |
| **v3.0** | Project-Scoped Enterprise Semantics | **Enterprise Ontology Anchor**, **`Project` Layer & JSON `.proj` Format**, **Multi-Process Tab Bar** | Evolved from single-diagram modeling to multi-process, ontology-grounded architecture ready for **EKA**, **DMN**, and **RDF**. |

---

## 🔗 Comprehensive Mapping to EKA & SKDL

This tool serves as a practical modeling workbench for [**Executable Knowledge Architecture ($EKA = (K, R, \Theta, Φ, Γ)$)**](https://xiaoqi.com) and the **Semantic Knowledge Development Lifecycle (SKDL)**:

### Mapping to the EKA Tuple: $EKA = (K, R, \Theta, \Phi, \Gamma)$

| EKA Component | Role in EKA | How v3.0 Maps to It |
| :--- | :--- | :--- |
| **$K$ — Knowledge** | Structured domain concepts, entities, and semantic definitions | **Enterprise Ontology** anchor, `BPMNElement` semantic typing, `<bpmn:documentation>`, and `.proj` process definitions. |
| **$R$ — Relationships & Reasoning** | Explicit structural/semantic relations and inference readiness | Cross-process links inside a `.proj` **Project**, sequence/message/data flows, ontology class lineage, and `.proj`-to-RDF readiness. |
| **$\Theta$ — Triggers & Rules** | Conditions, events, and decision logic activating behavior | Event definitions, boundary/catch/throw triggers, sequence flow conditions, and preparation for **DMN** decision tables. |
| **$\Phi$ — Execution** | Operational orchestration and runtime workflow execution | Process `isExecutable` semantics, multi-process orchestration across tabs, and execution-engine portable BPMN 2.0 XML. |
| **$\Gamma$ — Governance** | Scope boundaries, standards compliance, and lifecycle control | Top-level `.proj` **Project** boundary, OMG BPMN 2.0 specification compliance, NCName/XML validation, and overwrite protection. |

### Mapping Across the 7-Stage SKDL Progression

1. **Conceptual Modeling & Capture:** Authoring multiple end-to-end processes across **multi-process tabs** and quick-append workflows inside a `.proj` project.
2. **Semantic Description & Typing:** Moving beyond raw graphics via the **`BPMNElement` Semantic Model Tree** and **Metadata Inspector**.
3. **Knowledge Reuse & Enterprise Alignment:** Grounding process elements in a shared **Enterprise Ontology** layer rather than disconnected diagram labels.
4. **Architectural Governance ($\Gamma$):** Organizing multi-diagram models under a `.proj` project container with standards-compliant BPMN 2.0 XML and JSON persistence.
5. **Validation & Integrity:** Enforcing ID uniqueness/NCName rules, XML/JSON parsing checks, and two-way **Diagram / Split / XML** consistency.
6. **Semantic Reasoning ($R$):** Exposing explicit types, relationships, and ontology lineage—and researching direct **RDF** interpretation of `.proj` JSON—for querying and inference.
7. **Executable Knowledge ($\Theta, \Phi$):** Capturing event triggers, routing conditions, and execution intent today while paving the way for **DMN** rule evaluation and semantic orchestration.

---

## 🏗️ Positioning Across BPMN, DMN, and MES

Within the broader [**EA-PlayGround / Process Modeling**](https://github.com/EA-PlayGround/process_modeling) architecture, **Enterprise Process Ontology Studio (v3.0)** sits at the intersection of business process orchestration, decision automation, and operational execution:

| Layer / Standard | Primary Concern | How v3.0 Connects & Enables It |
| :--- | :--- | :--- |
| **BPMN 2.0** *(Orchestration & Flow)* | End-to-end activity sequencing, events, roles (Pools/Lanes), and cross-process collaboration | Provides the core visual, semantic, and XML modeling environment across multi-process project tabs. |
| **DMN** *(Decision Logic & Rules)* | Declarative business rules, decision tables, and FEEL expressions separated from routing clutter | Anchors Business Rule Tasks, Gateways, and Data Objects to the **Enterprise Ontology** so DMN decisions bind to the exact same domain concepts. |
| **MES** *(Manufacturing & Operational Execution)* | Shop-floor / operational execution, work orders, resource states, and real-time event tracking | Supplies structured process definitions, boundary/exception event patterns, and ontology-aligned entities that bridge enterprise workflows down to operational MES execution. |

---

## 🗺️ Roadmap & Next Steps

Building on **v3.0**, upcoming development focuses on closing the loop between visual modeling, formal semantics, and executable logic:

1. **Direct RDF / JSON-LD Interpretation of `.proj`:** Formalize how the standard JSON `.proj` project format maps directly into **RDF** triples/graphs (via JSON-LD contexts and IRI bindings) for SPARQL querying and OWL reasoning.
2. **Embedded DMN Decision Modeling:** Introduce **DMN 1.3+** decision table authoring and linking directly inside `.proj` projects so Business Rule Tasks and Gateways can reference executable decision models.
3. **Cross-Process & Enterprise Ontology Linking UI:** Expand interactive visual binding between BPMN elements across tabs and Enterprise Ontology classes/properties.
4. **MES & Execution Reference Patterns:** Add reusable templates and ontology mappings demonstrating **BPMN + DMN + MES** end-to-end operational scenarios.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| **`A`** | Open the **`•••` Search & Append/Attach** popup for the currently selected element |
| **`↑` / `↓` / `Enter`** | Navigate and select an element inside the `•••` search menu |
| **`Esc`** | Close active popup menus |
| **`Ctrl + Z` / `Cmd + Z`** | Undo last modeling action |
| **`Ctrl + Y` / `Cmd + Shift + Z`** | Redo modeling action |
| **`Ctrl + Enter` / `Cmd + Enter`** | Apply manual XML edits to the diagram canvas (in `Split` or `XML` view) |

---

## 🚀 Offline & Local Usage

Because **Enterprise Process Ontology Studio / Mini BPMN Modeling Playground** is packaged as a single self-contained HTML file:

1. Download `Enterprise_Process_Ontology_Studio_v3_0.html` from [SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/) or [GitHub Releases](https://github.com/EA-PlayGround/process_modeling/releases/tag/BPMN-modeling-playground-3.0).
2. Double-click the `.html` file to open it in any modern browser (Chrome, Edge, Firefox, Safari)—ideal for offline, workshop, or restricted intranet environments. *(Note: Initial CDN asset caching requires internet access on first load unless bundled locally.)*

---

## 🤝 Contributing & Resources

This project is part of the [**EA-PlayGround / Process Modeling**](https://github.com/EA-PlayGround/process_modeling) initiative exploring how structured knowledge evolves into executable processes:

- **EKA Home & Articles:** Visit [xiaoqi.com](https://xiaoqi.com) for architectural essays and release updates.
- **EKA & Ontology Engineering Book:** Explore *Mastering Ontology Engineering with Protégé and Pizza.owl* on [GitHub](https://github.com/yasenstar/protege_pizza) and [xiaoqi.com/publications](https://xiaoqi.com/publications).
- **Contribute & Give Feedback:** Star the repo, open issues or pull requests on [GitHub](https://github.com/EA-PlayGround/process_modeling/issues), or leave a review on [SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/)!

---

Last updated at 2026-12-06