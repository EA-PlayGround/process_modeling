# Mini BPMN Modeling Playground v1.0 — Comprehensive User Guide

**Mini BPMN Modeling Playground v1.0** (the foundational release of what later evolved into **Enterprise Process Ontology Studio / EPOS**) is a zero-install, single-file browser workbench powered by `bpmn-js`. Designed so process modelers can draw **OMG BPMN 2.0** diagrams and export standard artifacts without installing desktop modeling software, `v1.0` establishes the visual process-capture foundation of the tool.

---

## 1. Version Introduction & Journey from EKA to `v1.0`

### 1.1 Why `v1.0` Existed
Process modeling workshops often stall before the first box is drawn because participants lack matching desktop tools, licenses, or local runtime setups. `v1.0` removed that friction by shipping a single standalone HTML file that opens directly in any modern browser and writes standard OMG BPMN 2.0 XML alongside vector and raster images.

### 1.2 The Journey from EKA ($EKA = (K, R, \Theta, \Phi, \Gamma)$) to `v1.0`
In **Executable Knowledge Architecture** ($EKA = (K, R, \Theta, \Phi, \Gamma)$) and the **Semantic Knowledge Development Lifecycle (SKDL)**, operational knowledge begins at **Stage 1 — Conceptual Modeling & Capture**: turning tacit human work into explicit visual structure before formalizing IRIs, OWL classes, or executable rules.

| EKA Component | Role in EKA | State at `v1.0` |
| :--- | :--- | :--- |
| **$K$ — Knowledge** | Structured concepts, entities, and definitions | Captured informally through human-readable shape labels on the canvas |
| **$R$ — Relationships & Reasoning** | Explicit structural and semantic relations | Represented visually via directed BPMN sequence flows between nodes |
| **$\Theta$ — Triggers & Rules** | Events, conditions, and decision points | Captured visually with Start/End Events and Gateways |
| **$\Phi$ — Execution** | Machine-readable orchestration artifacts | Standard OMG BPMN 2.0 XML export (`.bpmn`), plus `.svg` and `.png` deliverables |
| **$\Gamma$ — Governance** | Naming discipline, standards compliance, and scope | Enforced at the diagram syntax level via OMG BPMN 2.0 compliance in `bpmn-js` |

---

## 2. Release Highlights (`v1.0` Baseline)

| Capability | v1.0 Behavior |
| :--- | :--- |
| **Zero-Install Single-File Workbench** | Runs directly in a modern web browser from a standalone HTML file powered by `bpmn-js`, requiring no local desktop installation or server setup |
| **Visual OMG BPMN 2.0 Canvas** | Interactive canvas for authoring standard BPMN 2.0 flow elements (events, tasks, gateways, and sequence flows) |
| **Artifact Exports** | Direct export of `.bpmn` (BPMN 2.0 XML), `.svg` (vector graphics), and `.png` (raster graphics) files |

---

## 3. Workspace Architecture & Detailed Usage (`v1.0`)

### 3.1 Single-Canvas Modeling Layout
* **Top Header Bar:** Displays the workbench title (`v1.0` baseline) alongside file import/export actions for `.bpmn`, `.svg`, and `.png`.
* **Left `bpmn-js` Shape Palette:** Provides drag-and-click placement for Start Events, Intermediate/End Events, Tasks, Gateways, and Pools/Data shapes.
* **Center BPMN 2.0 Canvas & Context Pad:** Full-viewport interactive canvas. Selecting any shape reveals the floating context pad to append downstream shapes, draw sequence flows, switch element types (wrench icon), or delete shapes.

### 3.2 File Management & Artifact Exports
* **Export `.bpmn`:** Serializes the active diagram into standard OMG BPMN 2.0 XML for sharing, reopening, or archiving in the repository `archive` subfolder and SourceForge releases.
* **Export `.svg`:** Produces crisp scalable vector output suitable for architecture documentation and slide decks.
* **Export `.png`:** Renders a raster image snapshot of the active BPMN 2.0 canvas.

---

## 4. Usage & Process Sample: *Customer Support Ticket Triage*

Use this compact, single-diagram process to practice zero-install BPMN 2.0 capture in `v1.0`:

* **Process Goal:** Triage an incoming customer support request, route urgent outages directly to Engineering, and resolve standard questions through Support.
* **Exact Nodes & Labels:**
  1. `StartEvent`: `Ticket Submitted`
  2. `Task`: `Classify Severity & Category`
  3. `ExclusiveGateway`: `Critical Outage?`
  4. Branch **`Yes`** $\rightarrow$ `Task`: `Escalate to On-Call Engineering` $\rightarrow$ `EndEvent`: `Incident Handed Off`
  5. Branch **`No`** $\rightarrow$ `Task`: `Send Standard Troubleshooting Guide` $\rightarrow$ `EndEvent`: `Ticket Resolved`
* **Sequence Flows:**
  * `Ticket Submitted` $\rightarrow$ `Classify Severity & Category` $\rightarrow$ `Critical Outage?`
  * `Critical Outage?` (`Yes`) $\rightarrow$ `Escalate to On-Call Engineering` $\rightarrow$ `Incident Handed Off`
  * `Critical Outage?` (`No`) $\rightarrow$ `Send Standard Troubleshooting Guide` $\rightarrow$ `Ticket Resolved`

---

Last updated at 2026-12-13