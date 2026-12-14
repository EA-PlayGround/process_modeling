# Mini BPMN Modeling Playground v1.1 — Comprehensive User Guide

**Mini BPMN Modeling Playground v1.1** builds on the zero-install `v1.0` `bpmn-js` browser canvas by focusing on live workshop speed and visual comfort. Specifically, **`v1.1`** introduces faster flow construction via the searchable **`•••` / `A` Quick-Append** workflow alongside **Light / Dark** canvas styling.

---

## 1. Version Introduction & Journey from EKA to `v1.1`

### 1.1 Why `v1.1` Was Built
Once teams began running live process-discovery sessions in the browser with `v1.0`, two practical bottlenecks stood out immediately: dragging elements repeatedly from the left palette slowed down real-time facilitation, and bright white screens caused eye fatigue during long architecture reviews. `v1.1` solved both without complicating the single-file footprint.

### 1.2 The Journey from EKA ($EKA = (K, R, \Theta, \Phi, \Gamma)$) to `v1.1`
Within **Executable Knowledge Architecture** ($EKA = (K, R, \Theta, \Phi, \Gamma)$), `v1.1` deepens **Stage 1 of SKDL (Conceptual Modeling & Capture)** by lowering the interaction cost of capturing domain activities and decision branches during live conversations.

| Step | Milestone | How It Advances EKA |
| :--- | :--- | :--- |
| **`v1.0`** | Zero-install BPMN 2.0 canvas + `.bpmn` / `.svg` / `.png` exports | Established standards-compliant process capture ($\Phi$) |
| **`v1.1`** | Searchable **`•••` / `A` Quick-Append** + **Light / Dark** themes | Accelerated live capture of activities ($K$), flows ($R$), and decision gateways ($\Theta$) in workshops |

---

## 2. What's New in v1.1 (Upgrade Highlights from v1.0)

| Capability | v1.0 Behavior | v1.1 Upgrade |
| :--- | :--- | :--- |
| **Flow Construction Speed** | Standard `bpmn-js` palette and context-pad element placement | Adds the searchable **`•••` / `A` Quick-Append** workflow for rapid keyboard- and search-driven element insertion |
| **Canvas Styling & Themes** | Single default canvas appearance | Introduces **Light / Dark** canvas styling for live workshops and extended modeling sessions |
| **Core v1.0 Canvas & Exports** | Single-file browser workbench with `.bpmn`, `.svg`, and `.png` exports | Preserved across `v1.1` |

---

## 3. Workspace Architecture & Detailed Usage (`v1.1`)

### 3.1 Theme & Canvas Controls
* **Light / Dark Theme Switcher:** Toggles the workspace and canvas between **Light** mode (suited for sunlit meeting rooms, projectors, and document embeds) and **Dark** mode (suited for extended desktop modeling sessions).
* **Searchable `•••` / `A` Quick-Append:** Select any node on the canvas, click **`•••`** in the context pad (or press **`A`**), type a partial BPMN element name (such as `User Task`, `Service Task`, or `Parallel Gateway`), and press `Enter` to insert and connect it immediately.

### 3.2 File Management & Artifact Exports
* **BPMN 2.0 XML (`.bpmn`):** Saves the active diagram with all shapes, labels, and sequence flows.
* **Graphics (`.svg`, `.png`):** Exports vector and raster snapshots matching the active diagram layout.

---

## 4. Usage & Process Sample: *Employee Laptop Provisioning*

This parallel-branch workflow showcases specialized BPMN task types inserted rapidly via **`•••` / `A` Quick-Append**:

* **Process Goal:** Provision hardware and identity access in parallel as soon as HR confirms a new hire's start date.
* **Exact Nodes & Labels:**
  1. `StartEvent`: `New Hire Confirmed`
  2. `UserTask`: `Select Role Hardware Profile`
  3. `ParallelGateway`: `Fork Provisioning`
  4. Upper Branch $\rightarrow$ `ServiceTask`: `Create SSO & Email Account`
  5. Lower Branch $\rightarrow$ `ManualTask`: `Image Laptop & Attach Asset Tag`
  6. `ParallelGateway`: `Join Provisioning`
  7. `SendTask`: `Email Pickup Instructions`
  8. `EndEvent`: `Workstation Ready`
* **Sequence Flows:**
  * `New Hire Confirmed` $\rightarrow$ `Select Role Hardware Profile` $\rightarrow$ `Fork Provisioning`
  * `Fork Provisioning` $\rightarrow$ `Create SSO & Email Account` $\rightarrow$ `Join Provisioning`
  * `Fork Provisioning` $\rightarrow$ `Image Laptop & Attach Asset Tag` $\rightarrow$ `Join Provisioning`
  * `Join Provisioning` $\rightarrow$ `Email Pickup Instructions` $\rightarrow$ `Workstation Ready`

---

Last updated at 2026-12-13