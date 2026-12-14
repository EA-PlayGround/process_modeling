# Enterprise Process Ontology Studio v4.0 — Comprehensive User Guide

**Enterprise Process Ontology Studio v4.0** marks the formal renaming of the workbench from *Mini BPMN Modeling Playground* to **Enterprise Process Ontology Studio**. Building on `v3.0`'s project layer and multi-process tabs, **`v4.0`** introduces **RDF / OWL** inspection and export, the full **Ontology Model Tree** and **Domain Ontology Classes** structure, the **Edit** menu (undo, redo, and clipboard workflows), and **instance-to-ontology mapping** with **Process vs. Global** IRI scope transitions and cross-process reuse highlighting.

---

## 1. Version Introduction & Journey from EKA to `v4.0`

### 1.1 Why `v4.0` Was a Turning Point
Up through `v3.0`, the Enterprise Ontology anchor lived inside the studio's proprietary `.proj` JSON format. To interoperate with Protégé, triple stores, and SPARQL reasoners, process models needed to compile directly into W3C **OWL / RDF** standards with unambiguous IRIs distinguishing process-local steps from enterprise-wide reusable concepts. That leap earned the tool its new name: **Enterprise Process Ontology Studio**.

### 1.2 The Journey from EKA ($EKA = (K, R, \Theta, \Phi, \Gamma)$) to `v4.0`
In **Executable Knowledge Architecture** ($EKA = (K, R, \Theta, \Phi, \Gamma)$), `v4.0` brings **SKDL Stage 6 (Semantic Reasoning, $R$)** online alongside earlier stages:

| Step | Milestone | How It Advances EKA |
| :--- | :--- | :--- |
| **`v1.0`–`v1.2`** | Zero-install canvas, Quick-Append, Light/Dark, `Diagram`/`Split`/`XML` | Visual and XML process capture ($\Phi$) |
| **`v2.0`** | Semantic model tree, metadata inspector, overwrite safeguards | Typed entries and descriptive metadata ($K$) |
| **`v3.0`** | Project umbrella, multi-process tabs, `.proj` JSON, Enterprise Ontology anchor | Multi-process governance ($\Gamma$) and shared project scope |
| **`v4.0`** | Formal rename, **RDF / OWL** export, **Ontology Model Tree**, **Domain Ontology Classes**, **Process vs. Global** IRI scopes, **Edit** menu | W3C OWL/RDF compilation ($K, R$), cross-process reuse, and full undo/redo/clipboard governance ($\Gamma$) |

---

## 2. What's New in v4.0 (Upgrade Highlights from v3.0)

| Capability | v3.0 Behavior | v4.0 Upgrade |
| :--- | :--- | :--- |
| **Formal Product Identity** | Known as Mini BPMN Modeling Playground | Formally renamed to **Enterprise Process Ontology Studio** to reflect synchronized BPMN 2.0 + OWL/RDF modeling |
| **RDF / OWL Inspection & Export** | JSON `.proj` and BPMN/graphic exports only | Adds live **RDF / OWL** serialization, in-app inspection, and ontology export |
| **Ontology Model Tree & Domain Ontology Classes** | High-level Enterprise Ontology anchor | Builds out the full **Ontology Model Tree** and **Domain Ontology Classes** structure in the left sidebar |
| **Instance-to-Ontology Mapping & IRI Scopes** | Static per-diagram element metadata | Adds **Process Specific** (`ProcessName_Element`) vs. **Ontology Global Element** (`ProjectName_Element`) IRI scope transitions and cross-process reuse highlighting |
| **Edit Menu & Clipboard Workflows** | Basic canvas editing | Adds the **Edit** menu with full **Undo**, **Redo**, **Copy**, **Cut**, **Paste**, and **Delete** workflows |

---

## 3. Workspace Architecture & Keyboard Shortcuts (`v4.0`)

* **Top Menu Bar:** Features the **Edit** menu (`Undo`, `Redo`, `Copy`, `Cut`, `Paste`, `Delete`) alongside project file actions and **RDF / OWL** inspection/export controls.
* **Left Sidebar:**
  * **Project Umbrella & Multi-Process Hierarchy:** Manages the project name, base IRI, and process diagrams.
  * **Domain Ontology Classes:** Manages domain classes assignable to BPMN elements.
  * **Ontology Model Tree:** Categorizes typed ontology individuals and highlights cross-process element reuse.
* **Right Sidebar (Element & Semantics Inspector):** Controls `RDFS:LABEL`, `RDFS:COMMENT`, assigned **Domain Ontology Class**, custom properties, and the **Process Specific** vs. **Ontology Global Element** IRI scope toggle.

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

## 4. Usage & Process Sample: *Digital Lending & Credit Reuse*

This two-process project showcases **Process Specific** vs. **Ontology Global Element** IRI scope transitions, Domain Ontology Class typing, and **Edit** menu clipboard reuse:

* **Project Name:** `DigitalLending`
* **Domain Ontology Classes:** `LoanApplication`, `CreditCheck`, `SanctionsScreening`
* **Process 1 — `Personal Loan Origination`:**
  * `StartEvent`: `Loan Application Received` (`LoanApplication`)
  * `ServiceTask`: `Verify Identity & Sanctions` (`SanctionsScreening` — **Ontology Global Element** $\rightarrow$ `DigitalLending_VerifyIdentitySanctions`)
  * `BusinessRuleTask`: `Score Personal Credit` (`CreditCheck` — **Process Specific** $\rightarrow$ `PersonalLoanOrigination_ScorePersonalCredit`)
  * `EndEvent`: `Loan Decision Issued`
* **Process 2 — `Small Business Credit Line`:**
  * `StartEvent`: `Credit Line Requested` (`LoanApplication`)
  * `ServiceTask`: `Verify Identity & Sanctions` (reused global element across processes)
  * `BusinessRuleTask`: `Score Business Financials` (`CreditCheck` — **Process Specific**)
  * `EndEvent`: `Facility Approved`

---

Last updated at 2026-12-13