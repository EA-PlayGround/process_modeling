# Mini BPMN Modeling Playground v2.0 — Comprehensive User Guide

**Mini BPMN Modeling Playground v2.0** marks the transition from a pure diagram-and-XML editor into a structured semantic modeling workbench. Building on `v1.2`'s two-way XML synchronization, **`v2.0`** lifts visual shapes into typed model entries with a collapsible left-hand semantic model tree, a right-hand metadata/properties inspector, and overwrite safeguards.

---

## 1. Version Introduction & Journey from EKA to `v2.0`

### 1.1 Why `v2.0` Was Built
Once diagrams grew beyond a dozen shapes, scanning a flat canvas or raw XML tags stopped scaling. More importantly, boxes only had a single text label—there was no structured place to inspect typed elements or enrich them with semantic notes and metadata.

### 1.2 The Journey from EKA ($EKA = (K, R, \Theta, \Phi, \Gamma)$) to `v2.0`
In **Executable Knowledge Architecture** ($EKA = (K, R, \Theta, \Phi, \Gamma)$), `v2.0` inaugurates **Stage 2 of SKDL (Semantic Description & Typing)**: shapes are lifted out of pure geometry into typed model entries inside a semantic tree, paired with a dedicated metadata inspector ($K$) and overwrite safeguards ($\Gamma$).

| Step | Milestone | How It Advances EKA |
| :--- | :--- | :--- |
| **`v1.0`–`v1.1`** | Zero-install canvas, Quick-Append, Light/Dark themes | Fast visual capture of workflows |
| **`v1.2`** | `Diagram` / `Split` / `XML` with `Ctrl/Cmd+Enter` | Dual visual + XML synchronization ($\Phi$) |
| **`v2.0`** | Collapsible semantic model tree, metadata inspector, overwrite safeguards | Typed model entries, structured descriptions ($K$), and safe editing ($\Gamma$) |

---

## 2. What's New in v2.0 (Upgrade Highlights from v1.2)

| Capability | v1.2 Behavior | v2.0 Upgrade |
| :--- | :--- | :--- |
| **Semantic Model Tree** | Elements navigated only visually on the canvas or in raw XML | Adds a collapsible left-hand semantic model tree presenting visual shapes as typed model entries |
| **Metadata & Properties Inspector** | Element inspection limited to canvas labels and raw XML attributes | Adds a dedicated right-hand metadata and properties inspector synchronized with the active selection |
| **Overwrite Safeguards** | Direct replacement on load/import actions | Introduces overwrite safeguards to protect in-progress modeling work |
| **Core v1.2 Capabilities** | `Diagram` / `Split` / `XML` views, `Ctrl/Cmd+Enter` XML apply, Quick-Append, Light/Dark themes, and `.bpmn` / `.svg` / `.png` exports | Preserved across `v2.0` |

---

## 3. Workspace Architecture & Detailed Usage (`v2.0`)

* **Collapsible Left Sidebar (Semantic Model Tree):** Groups and lists typed BPMN elements from the active diagram so modelers can jump directly to any event, task, gateway, or flow without panning across large canvases.
* **Center Workspace (`Diagram` | `Split` | `XML`):** Retains full canvas modeling, side-by-side XML inspection, and `Ctrl/Cmd+Enter` XML-to-canvas updates.
* **Right Sidebar (Metadata & Properties Inspector):** Displays and edits structured metadata and properties for the selected model entry in sync with canvas and tree clicks.
* **Overwrite Safeguards:** Protects unsaved work by guarding destructive reset or file-replacement actions.

---

## 4. Usage & Process Sample: *Vendor Security Onboarding*

This multi-step review process highlights tree navigation across distinct BPMN types and metadata enrichment in the right-hand inspector:

* **Process Goal:** Screen a new SaaS vendor for SOC 2 compliance and legal approval before activating procurement.
* **Exact Nodes & Metadata to Populate:**
  1. `StartEvent`: `Vendor Intake Submitted` — Note: `Triggered by Procurement intake form`
  2. `UserTask`: `Review SOC 2 Type II Report` — Note: `Verify encryption at rest and incident SLA`
  3. `ExclusiveGateway`: `Security Findings?` — Note: `Escalate high/critical gaps to InfoSec Lead`
  4. Branch **`Yes`** $\rightarrow$ `UserTask`: `Track Remediation Plan` $\rightarrow$ loops back to `Review SOC 2 Type II Report`
  5. Branch **`No`** $\rightarrow$ `ServiceTask`: `Register Approved Vendor in ERP` $\rightarrow$ `EndEvent`: `Vendor Active`

---

Last updated at 2026-12-13