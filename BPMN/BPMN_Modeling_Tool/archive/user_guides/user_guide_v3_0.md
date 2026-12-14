# Mini BPMN Modeling Playground v3.0 — Comprehensive User Guide

**Mini BPMN Modeling Playground v3.0** elevates single-diagram modeling into multi-process enterprise architecture. Building on `v2.0`'s semantic model tree and metadata inspector, **`v3.0`** introduces a top-level **Project** scope, JSON `.proj` project serialization, multi-process management, and an explicit **Enterprise Ontology** anchor linking diagrams to shared domain concepts.

---

## 1. Version Introduction & Journey from EKA to `v3.0`

### 1.1 Why `v3.0` Was Built
Real enterprises never run on one isolated diagram. Order capture, warehouse fulfillment, and billing live as separate processes that share the same customer, order, and invoice concepts. `v3.0` moved the studio from a single-file diagrammer to a multi-process project environment anchored to a shared Enterprise Ontology.

### 1.2 The Journey from EKA ($EKA = (K, R, \Theta, \Phi, \Gamma)$) to `v3.0`
In **Executable Knowledge Architecture** ($EKA = (K, R, \Theta, \Phi, \Gamma)$), `v3.0` unlocks **SKDL Stage 3 (Knowledge Reuse & Enterprise Alignment)** and **Stage 4 (Architectural Governance, $\Gamma$)**: multiple process diagrams now sit inside one governed **Project** umbrella backed by a unified JSON `.proj` persistence format.

| Step | Milestone | How It Advances EKA |
| :--- | :--- | :--- |
| **`v1.0`–`v1.2`** | Zero-install canvas, Quick-Append, Light/Dark, `Diagram`/`Split`/`XML` | Dual visual + XML capture ($\Phi$) |
| **`v2.0`** | Semantic model tree, metadata inspector, overwrite safeguards | Typed entries and semantic notes ($K$) |
| **`v3.0`** | Project umbrella, multi-process tabs, `.proj` JSON, Enterprise Ontology anchor | Multi-diagram governance ($\Gamma$) and shared domain concepts ($K, R$) |

---

## 2. What's New in v3.0 (Upgrade Highlights from v2.0)

| Capability | v2.0 Behavior | v3.0 Upgrade |
| :--- | :--- | :--- |
| **Top-Level Project Scope** | Single active diagram per session | Introduces a top-level **Project** umbrella grouping multiple process diagrams under one architecture |
| **Multi-Process Management** | One BPMN model loaded at a time | Supports creating, organizing, and switching across multiple process tabs/diagrams within a single workspace |
| **Project Persistence (`.proj`)** | Single-diagram `.bpmn` export only | Adds JSON `.proj` project serialization to save and reload multi-process workspaces together |
| **Enterprise Ontology Backbone** | Typed BPMN model tree without a shared ontology anchor | Adds an explicit **Enterprise Ontology** anchor connecting process diagrams to shared domain concepts |

---

## 3. Workspace Architecture & Detailed Usage (`v3.0`)

* **Left Sidebar (Project Scope, Multi-Process Tabs & Model Tree):** Houses the top-level **Project** umbrella, multi-process group/diagram switcher, and collapsible typed model tree anchored to the **Enterprise Ontology**.
* **Center Workspace:** Switches across multi-process diagrams while preserving `Diagram`, `Split`, and `XML` inspection (`Ctrl/Cmd+Enter`).
* **Right Sidebar (Metadata & Properties Inspector):** Inspects and updates properties for selected elements inside the active process diagram.
* **Project File Management (`.proj`):** Saves and reloads the full project scope, all process diagrams, and Enterprise Ontology links in a single JSON `.proj` file alongside single-diagram `.bpmn`, `.svg`, and `.png` exports.

---

## 4. Usage & Process Sample: *Retail Order & Returns Project*

This two-diagram project demonstrates why a single `.bpmn` file is not enough when two workflows share core domain concepts (`CustomerOrder`, `RefundAuthorization`):

* **Project Name:** `OmnichannelRetail`
* **Process 1 — `Store Order Fulfillment`:**
  * `StartEvent`: `Online Order Placed` $\rightarrow$ `UserTask`: `Pick & Pack Items` $\rightarrow$ `ServiceTask`: `Dispatch Carrier Shipment` $\rightarrow$ `EndEvent`: `Order Shipped`
* **Process 2 — `Customer Return & Refund`:**
  * `StartEvent`: `Return Parcel Received` $\rightarrow$ `UserTask`: `Inspect Returned Item` $\rightarrow$ `BusinessRuleTask`: `Evaluate Refund Policy` $\rightarrow$ `ServiceTask`: `Issue Customer Refund` $\rightarrow$ `EndEvent`: `Return Closed`

---

Last updated at 2026-12-13