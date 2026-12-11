# Enterprise Process Ontology Studio v4.3 — Comprehensive User Guide

**Enterprise Process Ontology Studio v4.3** advances the browser-based **BPMN 2.0 + OWL/RDF** modeling studio with full multi-process lifecycle governance, native file-system project saving, a restored two-way **Diagram + BPMN 2.0 XML Split Workspace**, and an interactive **Visualized Ontology Knowledge Graph** canvas.

---

## 1. What's New in v4.3 (Upgrade Highlights from v4.2)

| Capability | v4.2 Behavior | v4.3 Upgrade |
| :--- | :--- | :--- |
| **Save Project As... (`File → Save Project As...`)** | Single `Save Project (.proj.json)` action using a fixed project-derived filename | Adds **`Save Project As...`** (`Ctrl+Shift+S`) leveraging the browser **File System Access API (`showSaveFilePicker`)** so users can pick a target folder and custom filename (with automatic modal download fallback in sandboxed environments). Subsequent `Save Project` (`Ctrl+S`) saves directly to the chosen file handle. |
| **Process Rename & Delete with Full IRI/Ontology Cascade** | Processes could only be added, not renamed or deleted | Adds **`✎` (Rename)** and **`🗑` (Delete)** controls to every process card in **Process Hierarchy**. Renaming automatically updates `<bpmn:process>`, all process-scoped element IRIs, and linked `CallActivity` references (`ex:callsProcess`); deleting removes the process, cleans up owned ontology individuals, and unlinks any referencing Call Activities. |
| **Restored Classic `Diagram | Split | Ontology` Modes** | `Split` toggled sidebar visibility rather than showing XML | Restores the classic three-mode workspace: **Diagram** (full BPMN canvas), **Split** (side-by-side live **BPMN Canvas + BPMN 2.0 XML Editor** with a draggable divider), and **Ontology** (interactive visual **OWL/RDF Knowledge Graph**). |
| **Visualized Ontology Knowledge Graph Canvas** | Text-only OWL/RDF modal inspection | Clicking **Ontology** renders an interactive, filterable SVG **Knowledge Graph** displaying `ex:Project`, `ex:Process`, `ex:SubProcess`, `ex:CallActivity` (`ex:callsProcess`), Activities, Events, Gateways, and `Domain Ontology Classes` (`rdf:type`), synchronized bidirectionally with the **Element & Semantics Inspector**. |
| **Crisp Inline EKA BPMN Vector Brand Mark** | External image dependent | Embeds a crisp, high-DPI inline SVG **EKA BPMN** brain-and-knowledge-graph emblem directly in the top-left header so it renders reliably offline and in single-file deployments. |

---

## 2. Workspace Architecture & The Three View Modes

### 2.1 Persistent Studio Surround
* **Top Header Bar:**
  * **Left:** Inline SVG **EKA BPMN** brand emblem, title, **`v4.3`** badge, and `File`, `Edit`, `Export`, `View`, and `Help` menus.
  * **Right:** Quick-insert **`+ SubProcess`** and **`+ Call Activity`** buttons, **`OWL / RDF`** code inspector button, **`Diagram | Split | Ontology`** segmented switcher, and **Light/Dark (`☀️` / `🌙`)** theme toggle.
* **Left Sidebar:**
  * **Project Umbrella (`BPMN:PROJECT`):** Displays the active project name, active saved filename badge (e.g., `GlobalOrderFulfillment.proj.json`), and **Base Ontology IRI**.
  * **Process Hierarchy:** Interactive process cards with **`+ Process`**, **`✎` Rename**, and **`🗑` Delete** controls, plus amber **`LINKED`** badges for active `CallActivity` targets.
  * **Active Diagram Elements, Domain Ontology Classes & Ontology Model Tree:** Live synchronized lists and drag-to-reuse hierarchy.
* **Right Sidebar (Element & Semantics Inspector):**
  * Synchronized with both the **BPMN Canvas** and the **Ontology Knowledge Graph**—clicking any element on the BPMN diagram or any node in the Knowledge Graph loads its IRI, scope, domain class, SubProcess/CallActivity links, and custom properties.

### 2.2 Center Workspace Modes (`Diagram` | `Split` | `Ontology`)

1. **`Diagram` Mode:**
   * Dedicates the full center workspace to visual **BPMN 2.0** modeling with the quick-insert element strip and in-place **`+` / `−`** SubProcess toggle overlays.
2. **`Split` Mode (Diagram + Live BPMN 2.0 XML):**
   * Displays the visual **BPMN 2.0 Canvas** on the left and a live **BPMN 2.0 XML Editor** on the right, separated by a draggable vertical splitter bar.
   * **Visual → XML Sync:** Every drag, resize, rename, SubProcess toggle, or CallActivity link on the canvas updates the XML editor in real time.
   * **XML → Visual Sync:** Edit the raw BPMN 2.0 XML directly, click **Format XML** to pretty-print, and click **Apply to Canvas** (or press **`Ctrl+Enter` / `Cmd+Enter`**) to re-render the diagram and update the ontology.
3. **`Ontology` Mode (Visualized OWL/RDF Knowledge Graph):**
   * Replaces the BPMN canvas with an interactive **OWL / RDF Semantic Graph** viewport.
   * **Visual Encoding:**
     * **Indigo (`PROJ`):** Root `ex:Project` node connected via `ex:hasProcess`.
     * **Sky Blue (`PROC`):** `ex:Process` nodes connected to their elements via `ex:hasElement`.
     * **Cyan (`SUBP`):** `ex:SubProcess` individuals.
     * **Amber (`CALL`):** `ex:CallActivity` individuals with amber directed arrows labeled `ex:callsProcess` pointing to target `ex:Process` nodes.
     * **Emerald (`ACTI` / `EVEN` / `GATE`):** Activities, Events, and Gateways.
     * **Purple (`DOMA`):** Domain Ontology Classes linked via dashed `rdf:type` edges.
   * **Interactive Controls:** Pan by dragging the background, zoom with the mouse wheel, drag individual nodes to rearrange clusters, hover any node to inspect its full IRI tooltip, or click any node to inspect/edit its semantics in the right-hand **Element & Semantics Inspector**.
   * **Graph Filters & Search:**
     * `Scope: Entire Project` / `Scope: Active Process` toggle
     * `Domain Classes` visibility toggle
     * `SubProcess / CallActivity` visibility toggle
     * `SequenceFlows` (`ex:next`) visibility toggle
     * Live `Search node...` filter box and **Fit Graph** reset button.

---

## 3. Project File Management (`Save Project` & `Save Project As...`)

### 3.1 Saving with Location & Custom Filename (`Save Project As...`)
1. Open **`File → Save Project As...`** (or press **`Ctrl+Shift+S` / `Cmd+Shift+S`**).
2. In Chromium-based browsers supporting the **File System Access API**, a native OS file-save dialog opens so you can browse to any folder and enter a custom `.proj.json` filename.
3. Once saved, the header badge updates to your chosen filename and remembers the file handle—subsequent **`File → Save Project`** (`Ctrl+S`) calls write directly back to that file without re-prompting.
4. In browsers or sandboxed frames where `showSaveFilePicker` is restricted, v4.3 automatically opens a **Save Project As...** dialog allowing you to specify an alternative `.proj.json` filename for download.

### 3.2 Opening & Importing Files
* **`File → Open Project (.proj.json)`:** Restores multi-process projects from v4.2 or v4.3, preserving all diagrams, IRI scopes, domain classes, SubProcess states, and CallActivity links.
* **`File → Import BPMN (.bpmn / .xml)`:** Imports standard OMG BPMN 2.0 XML into the active process tab.

---

## 4. Process Lifecycle Governance (`Rename` & `Delete`)

### 4.1 Renaming a Process (`✎`) with Automatic IRI Cascade
1. Hover or click the **`✎`** button on any process card in **Process Hierarchy**.
2. Update the **Process Name** and/or **Process Group / Category** in the **Rename Process & Cascade IRIs** modal, previewing the updated OWL IRI (`<baseIri><NewProcessName>_Process`) in real time.
3. Click **Rename & Update IRIs**. Studio v4.3 automatically performs a three-way cascade:
   * Updates the `name` attribute on `<bpmn:process>` inside the diagram's BPMN 2.0 XML.
   * Re-computes all process-scoped element IRIs (`<baseIri><NewProcessName>_<Element>`) while preserving `Ontology Global` IRIs.
   * Updates `calledProcessIri` (and default `Call: <ProcessName>` labels) on every `bpmn:CallActivity` across all processes in the project that link to the renamed process.

### 4.2 Deleting a Process (`🗑`) with Ontology Cleanup
1. Click the **`🗑`** button on any process card in **Process Hierarchy** (projects require at least one active process).
2. Confirm in the **Delete Process & Ontology Individuals** modal. Studio v4.3 automatically:
   * Removes the process diagram and its `ex:Process` individual from the project.
   * Purges all process-scoped ontology elements, annotations, and custom properties owned by that process.
   * Scans all remaining processes and unlinks any `bpmn:CallActivity` that referenced the deleted process, removing stale `ex:callsProcess` triples from the OWL/RDF graph.

---

## 5. Complete Menu & Keyboard Shortcut Reference

### 5.1 Menu Bar Overview
* **File:** `New Project`, `Load v4.3 Sample Project`, `Save Project (.proj.json)`, `Save Project As...`, `Open Project (.proj.json)`, `Import BPMN (.bpmn / .xml)`, `Export Active BPMN (.bpmn)`.
* **Edit:** `Undo`, `Redo`, `Copy`, `Cut`, `Paste`, `Delete Selected`.
* **Export:** `Inspect & Export Turtle (.ttl)`, `Inspect & Export RDF/XML (.rdf)`, `Download .ttl File`, `Download .rdf File`, `Export Diagram (.svg)`, `Export Diagram (.png)`.
* **View:** `Diagram Mode`, `Split Mode (Diagram + XML)`, `Ontology Knowledge Graph`, `Zoom In`, `Zoom Out`, `Fit to Viewport`.
* **Help:** `v4.3 Guide, Shortcuts & EKA/SKDL`, `Load Multi-Process Demo`.

### 5.2 Keyboard Shortcuts

| Shortcut | Context | Action |
| :--- | :--- | :--- |
| **`Ctrl + S` / `Cmd + S`** | Global | Save Project (writes to active file handle or downloads `.proj.json`) |
| **`Ctrl + Shift + S` / `Cmd + Shift + S`** | Global | **Save Project As...** (choose folder & custom filename) |
| **`Ctrl + Enter` / `Cmd + Enter`** | Split XML Editor | Apply manual BPMN 2.0 XML edits to the visual canvas |
| **`Ctrl + Z` / `Cmd + Z`** | Canvas / Global | Undo last action (including process rename/delete & XML edits) |
| **`Ctrl + Y` / `Ctrl + Shift + Z`** | Canvas / Global | Redo last undone action |
| **`Ctrl + C` / `Cmd + C`** | BPMN Canvas | Copy selected BPMN element & semantic annotations |
| **`Ctrl + X` / `Cmd + X`** | BPMN Canvas | Cut selected BPMN element |
| **`Ctrl + V` / `Cmd + V`** | BPMN Canvas | Paste copied BPMN element |
| **`Delete` / `Backspace`** | BPMN Canvas | Delete selected element from canvas and ontology |

---

## 6. End-to-End Modeling & Ontology Tutorial (v4.3)

1. **Initialize or Load Demo:** Launch `enterprise-process-ontology-studio-v4.3.html` to start with the two-process *GlobalOrderFulfillment* sample (*Order-to-Cash Orchestration* and *Regional Tax & Invoicing*).
2. **Model SubProcesses & Call Activities (`Diagram` Mode):**
   * Click **`+`** on *Fulfillment & Packaging* (`bpmn:SubProcess`) to expand it, add internal tasks, and collapse it back with **`−`**.
   * Select *Call: Regional Tax & Invoicing* (`bpmn:CallActivity`) to see the target process highlighted in amber in **Process Hierarchy**, or click **Open Target** to jump directly into it.
3. **Inspect & Edit Live BPMN 2.0 XML (`Split` Mode):**
   * Switch to **Split** in the top-right bar, resize the divider to taste, inspect the generated `<bpmn:subProcess>` and `<bpmn:callActivity>` XML tags, and apply direct XML edits with **`Ctrl+Enter`**.
4. **Explore the Semantic Network (`Ontology` Mode):**
   * Switch to **Ontology** in the top-right bar to view the interactive **OWL / RDF Knowledge Graph**.
   * Toggle **SequenceFlows** or **Domain Classes**, search for `Tax`, click the amber `CallActivity` node to trace its `ex:callsProcess` edge to *Regional Tax & Invoicing*, and edit its `rdfs:comment` or `Domain Ontology Class` directly in the right inspector.
5. **Rename, Save As & Export:**
   * Click **`✎`** on *Regional Tax & Invoicing* to rename it and watch its IRI and linked `CallActivity` update automatically.
   * Click **`File → Save Project As...`** to save your `.proj.json` workspace, and **`OWL / RDF`** to export `.ttl` or `.rdf` files for triple-store ingestion.