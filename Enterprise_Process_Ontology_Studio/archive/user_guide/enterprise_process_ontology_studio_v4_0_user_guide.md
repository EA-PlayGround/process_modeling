# Enterprise Process Ontology Studio v4.0 — Comprehensive User Guide

**Enterprise Process Ontology Studio v4.0** marks the formal renaming of the workbench from *Mini BPMN Modeling Playground* to **Enterprise Process Ontology Studio**. Building on `v3.0`'s project layer and multi-process tabs, **`v4.0`** introduces **RDF / OWL** inspection and export, the full **Ontology Model Tree** and **Domain Ontology Classes** structure, the **Edit** menu (undo, redo, and clipboard workflows), and **instance-to-ontology mapping** with **Process vs. Global** IRI scope transitions and cross-process reuse highlighting.

---

## 1. What's New in v4.0 (Upgrade Highlights from v3.0)

| Capability | v3.0 Behavior | v4.0 Upgrade |
| :--- | :--- | :--- |
| **Formal Product Identity** | Known as Mini BPMN Modeling Playground | Formally renamed to **Enterprise Process Ontology Studio** to reflect synchronized BPMN 2.0 + OWL/RDF modeling |
| **RDF / OWL Inspection & Export** | JSON `.proj` and BPMN/graphic exports only | Adds live **RDF / OWL** serialization, in-app inspection, and ontology export |
| **Ontology Model Tree & Domain Ontology Classes** | High-level Enterprise Ontology anchor | Builds out the full **Ontology Model Tree** and **Domain Ontology Classes** structure in the left sidebar |
| **Instance-to-Ontology Mapping & IRI Scopes** | Static per-diagram element metadata | Adds **Process Specific** (`ProcessName_Element`) vs. **Ontology Global Element** (`ProjectName_Element`) IRI scope transitions and cross-process reuse highlighting |
| **Edit Menu & Clipboard Workflows** | Basic canvas editing | Adds the **Edit** menu with full **Undo**, **Redo**, **Copy**, **Cut**, **Paste**, and **Delete** workflows |

---

## 2. Workspace Architecture (`v4.0`)

* **Top Menu Bar:** Features the **Edit** menu (`Undo`, `Redo`, `Copy`, `Cut`, `Paste`, `Delete`) alongside project file actions and **RDF / OWL** inspection/export controls.
* **Left Sidebar:**
  * **Project Umbrella & Multi-Process Hierarchy:** Manages the project name, base IRI, and process diagrams.
  * **Domain Ontology Classes:** Manages domain classes assignable to BPMN elements.
  * **Ontology Model Tree:** Categorizes typed ontology individuals and highlights cross-process element reuse.
* **Right Sidebar (Element & Semantics Inspector):** Controls `RDFS:LABEL`, `RDFS:COMMENT`, assigned **Domain Ontology Class**, custom properties, and the **Process Specific** vs. **Ontology Global Element** IRI scope toggle.

---

## 3. Keyboard Shortcuts (`v4.0`)

| Shortcut | Context | Action |
| :--- | :--- | :--- |
| **`Ctrl + Z` / `Cmd + Z`** | Canvas / Global | Undo last diagram or semantic edit |
| **`Ctrl + Y` / `Cmd + Shift + Z`** | Canvas / Global | Redo edit |
| **`Ctrl + C` / `Cmd + C`** | BPMN Canvas | Copy selected element |
| **`Ctrl + X` / `Cmd + X`** | BPMN Canvas | Cut selected element |
| **`Ctrl + V` / `Cmd + V`** | BPMN Canvas | Paste copied element |
| **`Delete` / `Backspace`** | BPMN Canvas | Delete selected element |
| **`Ctrl + Enter` / `Cmd + Enter`** | XML Editor | Apply manual BPMN 2.0 XML edits to the visual canvas |

---

## 4. End-to-End Semantic Mapping Tutorial (`v4.0`)

1. **Launch `v4.0`:** Open the `v4.0` standalone HTML file from the [GitHub Archive Folder](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) or [SourceForge Files](https://sourceforge.net/projects/bpmn-modeling-playground/files/).
2. **Define Domain Ontology Classes:** Add domain concepts in the **Domain Ontology Classes** section of the left sidebar.
3. **Map Elements & Transition IRI Scopes:** Select a BPMN task, assign a domain class, add semantic labels/comments, and switch between **Process Specific** (`ProcessName_Element`) and **Ontology Global Element** (`ProjectName_Element`) to share reusable elements across processes.
4. **Inspect & Export RDF / OWL:** Open the **RDF / OWL** viewer to review the generated ontology graph and export it alongside your `.proj` project and `.bpmn` / `.svg` / `.png` deliverables.

---

Last updated at 2026-12-13