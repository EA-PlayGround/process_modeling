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
| **Live Web App (v1.2, latest)** | Instant zero-install browser modeling via GitHub Pages | [**Launch v1.2 Online**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/mini_bpmn_modeling_playground_by_yasen.html) |
| **Offline Download** | Self-contained HTML file & community ratings on SourceForge | [**Download on SourceForge**](https://sourceforge.net/projects/bpmn-modeling-playground/) |
| **Previous Releases** | Archived versions for reference (`v1.0`, `v1.1`) | [**Launch v1.1**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/archive/mini_bpmn_modeling_playground_by_yasen-v1.1.html) · [**Launch v1.0**](https://ea-playground.github.io/process_modeling/BPMN/BPMN_Modeling_Tool/archive/mini_bpmn_modeling_playground_by_yasen-v1.0.html) |

---

## ✨ Key Features

### 1. Strict OMG BPMN 2.0 Specification Compliance
- **Complete Element & Event Palette:** Model Start, Intermediate (Catch/Throw), Boundary (Interrupting & Non-Interrupting), and End Events across Message, Timer, Conditional, Link, Signal, Error, Escalation, Compensation, Cancel, and Terminate definitions.
- **Activities, Gateways & Swimlanes:** Full support for User, Service, Send, Receive, Manual, Business Rule, and Script Tasks; Expanded/Collapsed Sub-Processes and Call Activities; Exclusive (`XOR`), Parallel (`AND`), Inclusive (`OR`), Event-Based, and Complex Gateways; Pools, Lanes, Data Objects, Data Stores, and Annotations.
- **Pure Standards Serialization:** Exports clean `http://www.omg.org/spec/BPMN/20100524/MODEL` and `DI` XML files portable across all BPMN 2.0 tools and execution engines (Camunda, Flowable, Zeebe, etc.).

### 2. Searchable Quick-Append Menu (`•••` / Shortcut `A`)
- Click any existing element on the canvas and select **`•••`** in the context pad (or press **`A`**) to open a dark, keyboard-navigable BPMN 2.0 element catalog.
- Type keywords (e.g., `timer`, `message`, `boundary`, `gateway`, `data`) to filter and immediately append connected flow nodes or attach boundary events directly onto tasks and sub-processes.

### 3. Real-Time Two-Way XML Source View (`Diagram` / `Split` / `XML`)
- **`Diagram` Mode:** Distraction-free full-screen visual modeling canvas with Light and Dark grid themes.
- **`Split` Mode:** View visual modeling and live BPMN 2.0 XML side-by-side—every visual edit updates the XML source in real time.
- **`XML` Mode:** Full-screen BPMN 2.0 XML editor with formatting (`Reset / Format`), one-click clipboard copy, and direct code-to-canvas rendering (`Apply to Diagram` or `Ctrl+Enter`).

### 4. Seamless File Import & High-Resolution Export
- **Open & Drag-and-Drop:** Load existing `.bpmn` or `.xml` diagrams via the toolbar or by dragging files directly onto the canvas.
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

## 📁 Directory Contents

```text
BPMN/BPMN_Modeling_Tool/
├── README.md                                              # Tool documentation & user guide
├── mini_bpmn_modeling_playground_by_yasen.html            # Latest release (Diagram/Split/XML + "..." search)
├── archive/mini_bpmn_modeling_playground_by_yasen-v1.1.html       # v1.1 release ("..." search + Pizza Order starter)
└── archive/mini_bpmn_modeling_playground_by_yasen-v1.0.html       # Initial v1.0 release
```

---

## 🚀 Offline & Local Usage

Because **Mini BPMN Modeling Playground** is packaged as a single self-contained HTML file:
1. Download `mini_bpmn_modeling_playground_by_yasen-v1.2.html` from this folder or from [SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/).
2. Double-click the `.html` file to open it in any modern browser (Chrome, Edge, Firefox, Safari)—ideal for offline, workshop, or restricted intranet environments. *(Note: Initial CDN asset caching requires internet access on first load unless bundled locally).*

---

## 🤝 Contributing & Part of the Process Modeling Journey

This tool is developed as part of the [**EA-PlayGround / Process Modeling**](https://github.com/EA-PlayGround/process_modeling) repository, exploring how structured knowledge evolves into executable processes (**BPMN**, **DMN**, **MES**, and **Executable Knowledge Architecture**).

You are warmly welcome to **use, share, star, and contribute**:
- **Found a bug or have a feature idea?** Open an issue in the [repository](https://github.com/EA-PlayGround/process_modeling/issues).
- **Enjoying the tool?** Leave a rating or review on [SourceForge](https://sourceforge.net/projects/bpmn-modeling-playground/) or share your exported BPMN diagrams with the community!