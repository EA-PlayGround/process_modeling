# Mini BPMN Modeling Playground v1.0 — Comprehensive User Guide

**Mini BPMN Modeling Playground v1.0** (the original release of what later became **Enterprise Process Ontology Studio / EPOS**) is a zero-install, single-file browser workbench powered by `bpmn-js`. Designed so process modelers can draw **OMG BPMN 2.0** diagrams and export standard artifacts without installing desktop modeling software, `v1.0` establishes the visual canvas foundation of the studio.

---

## 1. Release Highlights (`v1.0` Baseline)

| Capability | v1.0 Behavior |
| :--- | :--- |
| **Zero-Install Single-File Workbench** | Runs directly in a modern web browser from a standalone HTML file powered by `bpmn-js`, requiring no local desktop installation or server setup |
| **Visual OMG BPMN 2.0 Canvas** | Interactive canvas for authoring standard BPMN 2.0 flow elements (events, tasks, gateways, and sequence flows) |
| **Artifact Exports** | Direct export of `.bpmn` (BPMN 2.0 XML), `.svg` (vector graphics), and `.png` (raster graphics) files |

---

## 2. Workspace Architecture (`v1.0`)

### 2.1 Single-Canvas Modeling Layout
* **Top Header Bar:** Displays the workbench title (`v1.0` baseline) alongside file import/export actions for `.bpmn`, `.svg`, and `.png`.
* **Center BPMN 2.0 Canvas:** Full-viewport interactive `bpmn-js` canvas with the left-hand shape palette and element context pad for connecting sequence flows and editing element labels inline.

---

## 3. File Management & Artifact Exports

### 3.1 Exporting Diagrams
* **Export `.bpmn`:** Serializes the active diagram into standard OMG BPMN 2.0 XML for sharing or archival in the repository `archive` subfolder and SourceForge releases.
* **Export `.svg`:** Produces scalable vector output suitable for architecture documentation and slide decks.
* **Export `.png`:** Renders a raster image snapshot of the active BPMN 2.0 canvas.

---

## 4. End-to-End Quickstart Tutorial (`v1.0`)

1. **Open the Standalone HTML File:** Launch the `v1.0` HTML file from the [GitHub Archive Folder](https://github.com/EA-PlayGround/process_modeling/tree/main/BPMN/BPMN_Modeling_Tool/archive) or [SourceForge Files](https://sourceforge.net/projects/bpmn-modeling-playground/files/) in a modern browser.
2. **Author a BPMN 2.0 Flow:** Place a Start Event, append tasks and gateways using the `bpmn-js` palette and context pad, and close the flow with an End Event.
3. **Label Elements:** Double-click any shape or sequence flow to assign readable names.
4. **Export Deliverables:** Save `.bpmn` for model persistence and export `.svg` or `.png` for stakeholder review.

---

Last updated at 2026-12-13