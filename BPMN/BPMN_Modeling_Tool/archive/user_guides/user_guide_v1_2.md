# Mini BPMN Modeling Playground v1.2 — Comprehensive User Guide

**Mini BPMN Modeling Playground v1.2** bridges visual BPMN 2.0 diagramming and direct code inspection. Building on `v1.1`'s Quick-Append ergonomics and Light/Dark themes, **`v1.2`** introduces **`Diagram` / `Split` / `XML`** workspace views with live two-way synchronization and `Ctrl/Cmd+Enter` XML-to-canvas updates.

---

## 1. Version Introduction & Journey from EKA to `v1.2`

### 1.1 Why `v1.2` Was Built
Visual diagrams hide exact element IDs, XML namespace declarations, and attribute names until export time. Architects debugging execution engines or comparing revisions in Git needed to see and edit the underlying BPMN 2.0 XML side by side with the visual canvas.

### 1.2 The Journey from EKA ($EKA = (K, R, \Theta, \Phi, \Gamma)$) to `v1.2`
In **Executable Knowledge Architecture** ($EKA = (K, R, \Theta, \Phi, \Gamma)$), `v1.2` is the first step toward **dual-projection modeling** (connecting visual capture with **SKDL Stage 5 — Validation & Integrity**): the diagram and its machine-readable serialization ($\Phi$) are treated as two synchronized views of one model rather than a one-way export.

| Step | Milestone | How It Advances EKA |
| :--- | :--- | :--- |
| **`v1.0`** | Zero-install BPMN 2.0 canvas + `.bpmn` / `.svg` / `.png` | Visual capture and file export ($\Phi$) |
| **`v1.1`** | Searchable **`•••` / `A` Quick-Append** + **Light / Dark** themes | Rapid workshop capture of $K$, $R$, and $\Theta$ |
| **`v1.2`** | **`Diagram` / `Split` / `XML`** modes + `Ctrl/Cmd+Enter` sync | Live two-way integrity between visual model and BPMN 2.0 XML ($\Phi, \Gamma$) |

---

## 2. What's New in v1.2 (Upgrade Highlights from v1.1)

| Capability | v1.1 Behavior | v1.2 Upgrade |
| :--- | :--- | :--- |
| **Workspace View Modes** | Single visual diagram canvas | Introduces **`Diagram` / `Split` / `XML`** workspace views so modelers can view the canvas, raw BPMN 2.0 XML, or both side by side |
| **Two-Way XML ↔ Canvas Sync** | XML only visible after exporting `.bpmn` | Live synchronization between visual edits and the BPMN 2.0 XML editor, with **`Ctrl/Cmd+Enter`** applying manual XML edits back to the canvas |
| **Core v1.1 Ergonomics** | Searchable `•••` / `A` Quick-Append, Light/Dark themes, and `.bpmn` / `.svg` / `.png` exports | Preserved across `v1.2` |

---

## 3. Workspace Architecture & Keyboard Shortcuts (`v1.2`)

1. **`Diagram` Mode:** Full-width visual BPMN 2.0 canvas with Quick-Append (`•••` / `A`) and Light/Dark styling.
2. **`Split` Mode:** Side-by-side visual BPMN 2.0 canvas and live BPMN 2.0 XML editor for inspecting tag structure as you draw.
3. **`XML` Mode:** Full-width BPMN 2.0 XML view for reviewing or editing element IDs, names, and XML attributes directly.

| Shortcut | Context | Action |
| :--- | :--- | :--- |
| **`Ctrl + Enter` / `Cmd + Enter`** | XML Editor (`Split` / `XML`) | Apply manual BPMN 2.0 XML edits to the visual canvas |

---

## 4. Usage & Process Sample: *Expense Reimbursement Check*

This compact process makes XML IDs, `name` attributes, and gateway branch tags immediately legible in **`Split`** view:

* **Process Goal:** Validate a submitted expense report, auto-approve small receipts, and route larger claims to a manager.
* **Exact Nodes & Labels:**
  1. `StartEvent` (`id="StartEvent_Expense"`): `Receipt Uploaded`
  2. `BusinessRuleTask` (`id="Task_CheckPolicy"`): `Validate Policy Cap`
  3. `ExclusiveGateway` (`id="Gateway_OverLimit"`): `Amount > $250?`
  4. Branch **`No`** $\rightarrow$ `ServiceTask` (`id="Task_AutoPay"`): `Queue Direct Deposit` $\rightarrow$ `EndEvent`: `Reimbursed`
  5. Branch **`Yes`** $\rightarrow$ `UserTask` (`id="Task_ManagerSignoff"`): `Manager Review` $\rightarrow$ `EndEvent`: `Reviewed`

---

Last updated at 2026-12-13