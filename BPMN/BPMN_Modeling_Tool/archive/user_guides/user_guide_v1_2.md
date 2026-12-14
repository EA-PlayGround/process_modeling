# Mini BPMN Modeling Playground v1.2 — Comprehensive User Guide

**Mini BPMN Modeling Playground v1.2** bridges visual BPMN 2.0 diagramming and direct code inspection. Building on `v1.1`'s Quick-Append ergonomics and Light/Dark themes, **`v1.2`** introduces **`Diagram` / `Split` / `XML`** workspace views with live two-way synchronization and `Ctrl/Cmd+Enter` XML-to-canvas updates.

---

## 1. What's New in v1.2 (Upgrade Highlights from v1.1)

| Capability | v1.1 Behavior | v1.2 Upgrade |
| :--- | :--- | :--- |
| **Workspace View Modes** | Single visual diagram canvas | Introduces **`Diagram` / `Split` / `XML`** workspace views so modelers can view the canvas, raw BPMN 2.0 XML, or both side by side |
| **Two-Way XML ↔ Canvas Sync** | XML only visible after exporting `.bpmn` | Live synchronization between visual edits and the BPMN 2.0 XML editor, with **`Ctrl/Cmd+Enter`** applying manual XML edits back to the canvas |
| **Core v1.1 Ergonomics** | Searchable `•••` / `A` Quick-Append, Light/Dark themes, and `.bpmn` / `.svg` / `.png` exports | Preserved across `v1.2` |

---

## 2. Workspace Architecture & View Modes (`v1.2`)

1. **`Diagram` Mode:** Full-width visual BPMN 2.0 canvas with Quick-Append (`•••` / `A`) and Light/Dark styling.
2. **`Split` Mode:** Side-by-side visual BPMN 2.0 canvas and live BPMN 2.0 XML editor for inspecting tag structure as you draw.
3. **`XML` Mode:** Full-width BPMN 2.0 XML view for reviewing or editing element IDs, names, and XML attributes directly.

---

## 3. Keyboard Shortcuts (`v1.2`)

| Shortcut | Context | Action |
| :--- | :--- | :--- |
| **`Ctrl + Enter` / `Cmd + Enter`** | XML Editor (`Split` / `XML`) | Apply manual BPMN 2.0 XML edits to the visual canvas |

---

## 4. End-to-End Two-Way XML Tutorial (`v1.2`)

1. **Open `v1.2`:** Load the `v1.2` standalone HTML file from the [GitHub Archive Folder](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) or [SourceForge Files](https://sourceforge.net/projects/bpmn-modeling-playground/files/).
2. **Switch to `Split` View:** Draw or rename tasks on the canvas and watch the underlying BPMN 2.0 XML update alongside it.
3. **Edit XML Directly:** Adjust an element's `name` attribute or XML structure in the editor and press **`Ctrl+Enter` / `Cmd+Enter`** to re-render the diagram on the canvas.
4. **Export Artifacts:** Export `.bpmn`, `.svg`, or `.png` once validated.

---

Last updated at 2026-12-13