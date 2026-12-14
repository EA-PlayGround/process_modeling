# Mini BPMN Modeling Playground v3.0 — Comprehensive User Guide

**Mini BPMN Modeling Playground v3.0** elevates single-diagram modeling into multi-process enterprise architecture. Building on `v2.0`'s semantic model tree and metadata inspector, **`v3.0`** introduces a top-level **Project** scope, JSON `.proj` project serialization, multi-process management, and an explicit **Enterprise Ontology** anchor linking diagrams to shared domain concepts.

---

## 1. What's New in v3.0 (Upgrade Highlights from v2.0)

| Capability | v2.0 Behavior | v3.0 Upgrade |
| :--- | :--- | :--- |
| **Top-Level Project Scope** | Single active diagram per session | Introduces a top-level **Project** umbrella grouping multiple process diagrams under one architecture |
| **Multi-Process Management** | One BPMN model loaded at a time | Supports creating, organizing, and switching across multiple process tabs/diagrams within a single workspace |
| **Project Persistence (`.proj`)** | Single-diagram `.bpmn` export only | Adds JSON `.proj` project serialization to save and reload multi-process workspaces together |
| **Enterprise Ontology Backbone** | Typed BPMN model tree without a shared ontology anchor | Adds an explicit **Enterprise Ontology** anchor connecting process diagrams to shared domain concepts |

---

## 2. Workspace Architecture (`v3.0`)

* **Left Sidebar (Project Scope, Multi-Process Tabs & Model Tree):** Houses the top-level **Project** umbrella, multi-process group/diagram switcher, and collapsible typed model tree anchored to the **Enterprise Ontology**.
* **Center Workspace:** Switches across multi-process diagrams while preserving `Diagram`, `Split`, and `XML` inspection (`Ctrl/Cmd+Enter`).
* **Right Sidebar (Metadata & Properties Inspector):** Inspects and updates properties for selected elements inside the active process diagram.

---

## 3. Project File Management (`.proj`)

* **Save Project (`.proj`):** Serializes the project scope, multi-process diagrams, and ontology-linked metadata into a single JSON `.proj` file.
* **Open Project (`.proj`):** Restores the full multi-process project workspace in one step, alongside single-diagram `.bpmn`, `.svg`, and `.png` exports.

---

## 4. End-to-End Multi-Process Tutorial (`v3.0`)

1. **Launch `v3.0`:** Open the `v3.0` HTML release from the [GitHub Archive Folder](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) or [SourceForge Files](https://sourceforge.net/projects/bpmn-modeling-playground/files/).
2. **Define the Project Umbrella:** Set your top-level project scope and organize related workflows across multiple process diagrams.
3. **Anchor to Shared Domain Concepts:** Connect process elements to the **Enterprise Ontology** backbone via the left-hand hierarchy and right-hand inspector.
4. **Persist as `.proj`:** Save the multi-process workspace to `.proj` JSON so all diagrams and domain links reload together.

---

Last updated at 2026-12-13