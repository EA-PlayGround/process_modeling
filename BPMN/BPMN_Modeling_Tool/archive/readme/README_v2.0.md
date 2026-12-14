# Mini BPMN Modeling Playground (by Yasen)

[![BPMN 2.0 Compliant](https://img.shields.io/badge/Standard-OMG%20BPMN%202.0-blue.svg)](https://www.omg.org/spec/BPMN/2.0/)
[![Latest Version](https://img.shields.io/badge/Version-v1.2-emerald.svg)](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool)
[![Powered by bpmn-js](https://img.shields.io/badge/Powered%20by-bpmn--js-orange.svg)](https://bpmn.io/toolkit/bpmn-js/)
[![Download Mini BPMN Modeling Playground](https://img.shields.io/sourceforge/dt/bpmn-modeling-playground.svg?label=SourceForge%20Downloads&color=blue)](https://sourceforge.net/projects/bpmn-modeling-playground/)

A lightweight, zero-install, single-page web application for designing, inspecting, and exporting **OMG BPMN 2.0** diagrams directly in any modern browser. Built on the open-source [`bpmn-js`](https://github.com/bpmn-io/bpmn-js) toolkit, this tool empowers learners, business analysts, enterprise architects, and developers to model standards-compliant business processes without heavyweight desktop software or vendor lock-in.

---

## 🌐 Quick Access & Downloads

| Channel | Description | Link |
| :--- | :--- | :--- |
| **Live Web App (v3.0, latest)** | Add enterprise ontology structure | [**Launch v3.0 Online**](https://sourceforge.net/projects/bpmn-modeling-playground/files/BPMN-modeling-playground-3.0/Enterprise_Process_Ontology_Studio_v3_0.html/download) |
| **Offline Download** | Self-contained HTML file & community ratings on SourceForge | [**Download on SourceForge**](https://sourceforge.net/projects/bpmn-modeling-playground/) |
| **Previous Releases** | Archived versions for reference (`v2.0`,`v1.2`, `v1.1`, `v1.0`) | - [**Launch v2.0**](https://sourceforge.net/projects/bpmn-modeling-playground/files/BPMN-modeling-playground-2.0/mini_bpmn_modeling_playground_v2_0.html/download)<br/>- [**Launch v1.2**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/mini_bpmn_modeling_playground_by_yasen-v1.2.html)<br/>- [**Launch v1.1**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/archive/mini_bpmn_modeling_playground_by_yasen-v1.1.html)<br/>- [**Launch v1.0**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/archive/mini_bpmn_modeling_playground_by_yasen-v1.0.html) |

---

## ✨ Key Features

### 1. Strict OMG BPMN 2.0 Specification Compliance

- **Complete Element & Event Palette:** Model Start, Intermediate (Catch/Throw), Boundary (Interrupting & Non-Interrupting), and End Events across Message, Timer, Conditional, Link, Signal, Error, Escalation, Compensation, Cancel, and Terminate definitions.
- **Activities, Gateways & Swimlanes:** Full support for User, Service, Send, Receive, Manual, Business Rule, and Script Tasks; Expanded/Collapsed Sub-Processes and Call Activities; Exclusive (`XOR`), Parallel (`AND`), Inclusive (`OR`), Event-Based, and Complex Gateways; Pools, Lanes, Data Objects, Data Stores, and Annotations.
- **Pure Standards Serialization:** Exports clean `http://www.omg.org/spec/BPMN/20100524/MODEL` and `DI` XML files portable across all BPMN 2.0 tools and execution engines (Camunda, Flowable, Zeebe, etc.).

### 2. Semantic Model Tree (`BPMNElement` Ontology View — *New in v2.0*)

- **Ontological Hierarchy:** Inspect all active model instances in a collapsible left-hand Model Tree rooted at `BPMNElement` (`owl:Thing`), automatically organized into Event, Activity, Gateway, Swimlane, Artifact & Data, and ConnectingObject branches.
- **Live Filtering & Navigation:** Filter elements by label, ID, or BPMN class name, and click any node in the tree to select it and center it on the modeling canvas.****

### 3. Element Metadata & Properties Inspector (*New in v2.0*)

- **Live Attribute Editing:** Inspect and edit **Element ID** (with XML NCName and uniqueness validation), **Name / Label**, and standard `<bpmn:documentation>` annotations in the collapsible right-hand **Metadata** panel.
- **Context-Aware Properties & Lineage:** Automatically surface type-specific settings -- including `isExecutable` for Processes, `conditionExpression` for Sequence Flows, `cancelActivity` for Boundary Events, and event trigger definitions -- alongside the element's full RDF/Ontology class lineage

### 4. Searchable Quick-Append Menu (`•••` / Shortcut `A`)

- Click any existing element on the canvas and select **`•••`** in the context pad (or press **`A`**) to open a dark, keyboard-navigable BPMN 2.0 element catalog.
- Type keywords (e.g., `timer`, `message`, `boundary`, `gateway`, `data`) to filter and immediately append connected flow nodes or attach boundary events directly onto tasks and sub-processes.

### 5. Real-Time Two-Way XML Source View (`Diagram` / `Split` / `XML`)

- **`Diagram` Mode:** Distraction-free full-screen visual modeling canvas with Light and Dark grid themes.
- **`Split` Mode:** View visual modeling and live BPMN 2.0 XML side-by-side—every visual edit updates the XML source in real time.
- **`XML` Mode:** Full-screen BPMN 2.0 XML editor with formatting (`Reset / Format`), one-click clipboard copy, and direct code-to-canvas rendering (`Apply to Diagram` or `Ctrl+Enter`).

### 6. Smart File Management, Overwrite Protection & High-DPI Export (*Enhanced in v2.0*)

- **Open, Drag-and-Drop & Active File Tracking:** Load existing `.bpmn` or `.xml` diagrams via the toolbar (with File System Access API support where available) or by dragging files directly onto the canvas, with the active filename displayed in the header bar.
- **Overwrite Confirmation Dialog:** Saving an opened file prompts an **Overwrite existing file?** confirmation model allowing you to overwrite the source file in place, download a `_copy.bpmn` variant, or cancel safety.
- **Multi-Format Export:** Save standard `.bpmn` XML files, crisp vector `.svg` graphics, or high-DPI `.png` images ready for documentation and presentations.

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

Because **Mini BPMN Modeling Playground** is packaged as a single self-contained HTML file:

1. Download `mini_bpmn_modeling_playground_by_yasen` from this folder or from [SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/).
2. Double-click the `.html` file to open it in any modern browser (Chrome, Edge, Firefox, Safari)—ideal for offline, workshop, or restricted intranet environments. *(Note: Initial CDN asset caching requires internet access on first load unless bundled locally).*

---

## 🤝 Contributing & Part of the Process Modeling Journey

This tool is developed as part of the [**EA-PlayGround / Process Modeling**](https://github.com/EA-PlayGround/process_modeling) repository, exploring how structured knowledge evolves into executable processes (**BPMN**, **DMN**, **MES**, and [**Executable Knowledge Architecture**](https://xiaoqi.com)).

You are warmly welcome to **use, share, star, and contribute**:
- **Found a bug or have a feature idea?** Open an issue in the [repository](https://github.com/EA-PlayGround/process_modeling/issues).
- **Enjoying the tool?** Leave a rating or review on [SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/) or share your exported BPMN diagrams with the community!

---

Last updated at 2026-12-06