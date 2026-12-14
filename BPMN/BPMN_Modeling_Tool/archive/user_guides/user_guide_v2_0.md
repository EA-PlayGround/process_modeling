# Mini BPMN Modeling Playground v2.0 — Comprehensive User Guide

**Mini BPMN Modeling Playground v2.0** marks the transition from a pure diagram-and-XML editor into a structured semantic modeling workbench. Building on `v1.2`'s two-way XML synchronization, **`v2.0`** lifts visual shapes into typed model entries with a collapsible left-hand semantic model tree, a right-hand metadata/properties inspector, and overwrite safeguards.

---

## 1. What's New in v2.0 (Upgrade Highlights from v1.2)

| Capability | v1.2 Behavior | v2.0 Upgrade |
| :--- | :--- | :--- |
| **Semantic Model Tree** | Elements navigated only visually on the canvas or in raw XML | Adds a collapsible left-hand semantic model tree presenting visual shapes as typed model entries |
| **Metadata & Properties Inspector** | Element inspection limited to canvas labels and raw XML attributes | Adds a dedicated right-hand metadata and properties inspector synchronized with the active selection |
| **Overwrite Safeguards** | Direct replacement on load/import actions | Introduces overwrite safeguards to protect in-progress modeling work |
| **Core v1.2 Capabilities** | `Diagram` / `Split` / `XML` views, `Ctrl/Cmd+Enter` XML apply, Quick-Append, Light/Dark themes, and `.bpmn` / `.svg` / `.png` exports | Preserved across `v2.0` |

---

## 2. Workspace Architecture (`v2.0`)

* **Collapsible Left Sidebar (Semantic Model Tree):** Lists typed BPMN elements from the active diagram so modelers can locate and select nodes without panning across large canvases.
* **Center Workspace (`Diagram` | `Split` | `XML`):** Retains full canvas modeling, side-by-side XML inspection, and `Ctrl/Cmd+Enter` XML-to-canvas updates.
* **Right Sidebar (Metadata & Properties Inspector):** Displays and edits metadata and properties for the currently selected model entry.

---

## 3. Data Safety & Artifact Exports

* **Overwrite Safeguards:** Prompts/guards against accidental loss of unsaved diagram edits during destructive workspace actions.
* **Exports:** Continues supporting `.bpmn`, `.svg`, and `.png` output.

---

## 4. End-to-End Structured Modeling Tutorial (`v2.0`)

1. **Launch `v2.0`:** Open the `v2.0` HTML release from the [GitHub Archive Folder](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) or [SourceForge Files](https://sourceforge.net/projects/bpmn-modeling-playground/files/).
2. **Navigate via the Semantic Model Tree:** Expand the left-hand tree to inspect typed elements across your diagram and click entries to focus them.
3. **Enrich Element Metadata:** Use the right-hand inspector to maintain element metadata and properties, verifying changes in `Split` XML view when needed.
4. **Export Deliverables:** Save `.bpmn`, `.svg`, and `.png` files safely with overwrite protections active.

---

Last updated at 2026-12-13