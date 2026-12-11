# Enterprise Process Ontology Studio (`v4.3`) — Comprehensive Dependency, License & GPL-3.0 Compatibility Audit

* **Audited Release Artifact:** `enterprise_process_ontology_studio_v4_3.html` (`169,331` bytes, identical in byte count to `Enterprise_Process_Ontology_Studio/enterprise_process_ontology_studio.html` in commit `d79986a`)
* **Audited Repository Archive:** `Enterprise Process Ontology Studio v4.3 source code.zip` (`12,451,392` bytes, `250` entries)
* **Declared Project License:** GNU General Public License v3.0 (`LICENSE`, `35,149` bytes at repository root)
* **Audit Purpose:** Verify all direct and transitive dependencies, evaluate GPL-3.0 compatibility, inspect bundled third-party assets, identify missing attribution/license notices, and establish a clean licensing foundation for the open-source **EKA** ecosystem.

---

## 1. Executive Summary

| Audit Dimension | Finding | Risk Level |
| :--- | :--- | :---: |
| **Runtime External Dependencies (`v4.3` HTML)** | **2 external runtime libraries** loaded via CDN (`bpmn-js@17.11.1` and Tailwind Play CDN), plus **1 system/CSS font stack** (`Inter` / `JetBrains Mono` fallback without external font CDN requests). | **Low** |
| **Repository Bundled Dependencies (`ZIP`)** | `BPMN/BPMN_Modeling_Tool/bpmn-js/dist/` bundles pre-built `bpmn-js` distribution JS/CSS and `bpmn-font` icon webfonts (`eot`, `svg`, `ttf`, `woff`, `woff2`), plus **Camunda Academy educational assets** (`BPMN/Camunda_BPMN_*`). | **Medium** |
| **GPL-3.0 Compatibility** | **100% Compatible.** Both `bpmn-js` (bpmn.io License) and Tailwind CSS (MIT) are GPL-3.0 compatible. No AGPL, SSPL, Commons Clause, or proprietary runtime dependencies exist in `v4.3`. | **None** |
| **Attribution & Notice Compliance** | **Action Needed.** Neither the single-file `enterprise_process_ontology_studio_v4_3.html` nor the repository includes a `NOTICE` / `THIRD-PARTY-LICENSES.md` file preserving the **bpmn.io copyright & watermark requirement**, **MIT license texts** (`diagram-js`, Tailwind CSS), or **SIL OFL 1.1 / Fontello** font notices. | **Medium** |
| **Camunda Training Materials in Repo ZIP** | The repository ZIP contains Camunda BPMN training PDFs/diagrams (`Camunda_2025-BPMN-Poster_EN_dark_24x18in.pdf`, `BPMN/Camunda_BPMN_*`) under the same GPL-3.0 root `LICENSE` without third-party copyright isolation. | **Medium–High** |

---

## 2. Dependency Inventory (Direct & Transitive)

### 2.1 Runtime Dependencies in `enterprise_process_ontology_studio_v4_3.html`

Inspection of the `<head>` and `<script>` blocks of `enterprise_process_ontology_studio_v4_3.html` confirms there are **no hidden trackers, analytics scripts, or undocumented external API calls**. All runtime dependencies are declared explicitly:

1. **Tailwind CSS Play CDN (Direct — UI Styling Runtime)**
   * **Reference in HTML:** `<script src="https://cdn.tailwindcss.com"></script>` (Line 8)
   * **Role:** In-browser JIT CSS utility compiler used for layout, dark mode (`darkMode: 'class'`), and responsive styling.
2. **`bpmn-js` v17.11.1 (Direct — Core BPMN 2.0 Modeling Engine)**
   * **References in HTML:**
     * `https://unpkg.com/bpmn-js@17.11.1/dist/assets/diagram-js.css` (Line 22)
     * `https://unpkg.com/bpmn-js@17.11.1/dist/assets/bpmn-js.css` (Line 23)
     * `https://unpkg.com/bpmn-js@17.11.1/dist/assets/bpmn-font/css/bpmn.css` (Line 24)
     * `https://unpkg.com/bpmn-js@17.11.1/dist/bpmn-modeler.development.js` (Line 25)
   * **Role:** Core BPMN 2.0 diagram parsing, canvas rendering, modeling command stack, and XML serialization (`window.BpmnJS`).
   * **Note on Build Variant:** `v4.3` currently loads `bpmn-modeler.development.js` (`~1.71 MB` unminified) rather than `bpmn-modeler.production.min.js` (`~665 KB`). Both share the exact same license, though switching to `.production.min.js` reduces payload size by ~61%.
3. **Transitive Dependencies Bundled Inside `bpmn-js@17.11.1`:**
   * `diagram-js` (bpmn.io — MIT License): Canvas, eventBus, modeling, selection, commandStack, overlays, zoom/scroll.
   * `bpmn-moddle` & `moddle` & `moddle-xml` (bpmn.io — MIT License): OMG BPMN 2.0 XSD metamodel and XML reader/writer.
   * `tiny-svg`, `min-dom`, `min-dash`, `ids`, `inherits-browser`, `object-refs` (bpmn.io — MIT License): DOM/SVG manipulation and ID generation utilities.
   * `bpmn-font` (bpmn.io — SIL Open Font License 1.1 / MIT, built via Fontello using Font Awesome / Entypo / Iconic glyphs): Vector icon font loaded dynamically by `bpmn.css` (`bpmn.woff2`, `bpmn.woff`, `bpmn.ttf`).
4. **Font Stack Declarations (CSS Only — Zero External Requests):**
   * `Inter` and `JetBrains Mono` are referenced in `tailwind.config.theme.extend.fontFamily` alongside system fallbacks (`system-ui`, `-apple-system`, `SFMono-Regular`, `Menlo`, `monospace`), with **no Google Fonts `<link>` or external font download**.

---

## 3. License Matrix

| Component | Version / Source | Relationship | License | Copyright Holder |
| :--- | :--- | :--- | :--- | :--- |
| **Enterprise Process Ontology Studio** | `v4.3` (First-party code) | Root Application | **GNU GPL-3.0** | Yasen / EA-PlayGround |
| **`bpmn-js`** | `17.11.1` (CDN & Repo `bpmn-js/dist/`) | Direct Runtime | **bpmn.io License** (MIT + visual watermark preservation clause) | bpmn.io / Camunda Services GmbH |
| **`diagram-js`** | Bundled in `bpmn-js@17.11.1` | Transitive (Core) | **MIT License** | bpmn.io / Camunda Services GmbH |
| **`bpmn-moddle` / `moddle` / `moddle-xml`** | Bundled in `bpmn-js@17.11.1` | Transitive (Core) | **MIT License** | bpmn.io / Camunda Services GmbH |
| **`min-dom` / `min-dash` / `tiny-svg` / `ids`** | Bundled in `bpmn-js@17.11.1` | Transitive (Utility) | **MIT License** | bpmn.io / Camunda Services GmbH |
| **`bpmn-font` (`bpmn.css`, `.woff2`, `.ttf`, etc.)** | Bundled in `bpmn-js@17.11.1` | Direct Asset / Transitive | **SIL OFL 1.1** (fonts) & **MIT** (CSS mappings) | bpmn.io (Fontello glyph sources: SIL OFL / MIT / CC-BY) |
| **Tailwind CSS (Play CDN)** | `v3.x` (`cdn.tailwindcss.com`) | Direct Runtime | **MIT License** | Tailwind Labs, Inc. |
| **OMG BPMN 2.0 / OWL / RDF Schemas** | XML/IRI namespaces (`omg.org`, `w3.org`) | Standards / Namespace IRIs | **W3C Software & Document License / OMG Royalty-Free Spec** | W3C / Object Management Group (OMG) |

---

## 4. GPL-3.0 Compatibility Analysis

### 4.1 Outbound Compatibility (`Third-Party Dependencies → Your GPL-3.0 Project`)
* **MIT-Licensed Components (`diagram-js`, `bpmn-moddle`, Tailwind CSS, utilities):** **Fully compatible** with GPL-3.0. MIT is a permissive license that allows sublicensing/distribution within a larger GPL-3.0 work provided the original MIT copyright notice and permission notice are preserved.
* **`bpmn-js` (bpmn.io License):** **Fully compatible** with GPL-3.0.
  * The bpmn.io License is an MIT-style license with **one specific condition**: if you use `bpmn-js` in an application, you **must not remove or obscure the `bpmn.io` project logo/link watermark** rendered in the bottom-right corner of the BPMN canvas unless you hold a commercial license from Camunda/bpmn.io.
  * **Verification in `v4.3` HTML:** Checked `enterprise_process_ontology_studio_v4_3.html` CSS (`lines 27–133`) and JS (`lines 820–1600`). There is **no CSS rule (`display: none`, `visibility: hidden`, `opacity: 0`) hiding `.bjs-powered-by`**. Therefore, `v4.3` complies technically with the bpmn.io watermark condition.
* **`bpmn-font` (SIL OFL 1.1):** **Compatible** when distributed alongside software under GPL-3.0 (FOSS font embedding/bundling exception; fonts themselves remain under SIL OFL 1.1).

### 4.2 Inbound & Downstream Adoption (`Other Open-Source Projects Adopting Your Studio`)
* Because your repository root `LICENSE` is **GPL-3.0**:
  * **Other GPL-3.0 or AGPL-3.0 projects** can freely embed, fork, and distribute `Enterprise Process Ontology Studio` with zero friction.
  * **Permissive open-source projects (Apache-2.0, MIT, BSD-3-Clause)** *cannot* directly bundle GPL-3.0 code into an Apache-2.0/MIT distribution without relicensing their combined work under GPL-3.0 (due to GPL-3.0's strong copyleft requirement). However, they can **call it externally**, **exchange `.bpmn`, `.proj.json`, `.ttl`, and `.rdf` files**, or **consume exported OWL/RDF ontologies** without copyleft propagation.

---

## 5. Bundled Code & Repository Archive Audit

### 5.1 Single-File HTML (`enterprise_process_ontology_studio_v4_3.html`)
* **First-Party Code (~98% of file):** All HTML structure, inline SVG `EKA BPMN` emblem, multi-process state management, `SubProcess` expand/collapse overlay engine, `CallActivity` linker, two-way XML editor, interactive SVG OWL/RDF Knowledge Graph visualizer, and Turtle/RDF-XML serializer are original code authored by Yasen.
* **Third-Party Code Inside HTML:** Zero copy-pasted third-party JS libraries are inlined inside the HTML file itself; `bpmn-js` and Tailwind CSS are loaded dynamically from `unpkg.com` and `cdn.tailwindcss.com`.
* **Missing in HTML:** There is currently **no HTML header comment block** stating:
  1. The SPDX license identifier (`SPDX-License-Identifier: GPL-3.0-or-later` or `GPL-3.0`),
  2. Copyright notice for Yasen / EA-PlayGround, and
  3. Third-party attribution notices for `bpmn-js` (bpmn.io) and Tailwind CSS.

### 5.2 Repository Source Code ZIP (`EA-PlayGround-process_modeling-d79986a`)
Auditing all 250 entries in the source ZIP uncovered two important items outside `enterprise_process_ontology_studio_v4_3.html`:

1. **Bundled `bpmn-js` Distribution Folder (`BPMN/BPMN_Modeling_Tool/bpmn-js/dist/`):**
   * Contains `bpmn-modeler.development.js`, `bpmn-modeler.production.min.js`, `bpmn-viewer.*`, `bpmn-navigated-viewer.*`, CSS files, and `bpmn-font/*`.
   * **Finding:** This folder redistributes `bpmn-js` binaries/assets directly in your repository, **but `bpmn-js`'s `LICENSE` file is not included inside `BPMN/BPMN_Modeling_Tool/bpmn-js/`**. Redistributing MIT / bpmn.io files without their license text violates the MIT/bpmn.io redistribution condition (*"The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software"*).
2. **Camunda Academy Materials (`BPMN/Camunda_BPMN_1-Foundation/` through `BPMN_3-Advanced/`):**
   * Contains `Camunda_2025-BPMN-Poster_EN_dark_24x18in.pdf` (`2.33 MB`) and Camunda course `.bpmn`/`.png`/`.md` files inside a repository whose top-level `LICENSE` is GPL-3.0.
   * **Finding:** Camunda's training posters and course materials are copyrighted by **Camunda Services GmbH** (typically governed by Camunda's educational/community terms, not GPL-3.0). Placing them under a blanket GPL-3.0 root `LICENSE` without a disclaimer clarifying third-party copyright ownership creates legal ambiguity for downstream users cloning the repo.

---

## 6. Attribution Requirements (What You Must Include)

To be 100% compliant with every dependency license in `v4.3`:

1. **`bpmn-js` & `diagram-js` (bpmn.io License / MIT):**
   * Preserve the `bpmn.io` logo link (`.bjs-powered-by`) in the lower-right corner of the BPMN modeling canvas (already compliant—keep it visible).
   * Include the full copyright notice (`Copyright (c) 2014-present Camunda Services GmbH`) and bpmn.io / MIT license text in:
     * `THIRD-PARTY-LICENSES.md` / `NOTICE` at the repository root and in `Enterprise_Process_Ontology_Studio/`,
     * `BPMN/BPMN_Modeling_Tool/bpmn-js/LICENSE` (alongside the bundled `dist/` files), and
     * A compact header comment inside `enterprise_process_ontology_studio_v4_3.html` (and inside the `Help` modal).
2. **Tailwind CSS (MIT License):**
   * Include `Copyright (c) Tailwind Labs, Inc.` and MIT license notice in `THIRD-PARTY-LICENSES.md` and the HTML header comment.
3. **`bpmn-font` (SIL OFL 1.1):**
   * Include the SIL Open Font License 1.1 notice in `THIRD-PARTY-LICENSES.md` and `BPMN/BPMN_Modeling_Tool/bpmn-js/LICENSE`.

---

## 7. Prioritized Remediation Plan

| Priority | Action Item | Target Location | Effort |
| :---: | :--- | :--- | :---: |
| **P1 (Immediate)** | Add a `THIRD-PARTY-LICENSES.md` (and `NOTICE`) file containing full license texts and copyright notices for `bpmn-js`, `diagram-js`, `bpmn-moddle`, `bpmn-font` (SIL OFL 1.1), and Tailwind CSS (MIT). | Repo root & `Enterprise_Process_Ontology_Studio/` | 15 mins |
| **P1 (Immediate)** | Copy the official `bpmn-js` `LICENSE` file into `BPMN/BPMN_Modeling_Tool/bpmn-js/LICENSE` so bundled `dist/` files carry their required license text. | `BPMN/BPMN_Modeling_Tool/bpmn-js/LICENSE` | 5 mins |
| **P2 (Next Release `v4.3.1` / `v4.4`)** | Add an SPDX & third-party attribution header comment block at line 1 of `enterprise_process_ontology_studio.html`, and add an **About & Licenses** section in the `Help` modal. | `enterprise_process_ontology_studio.html` | 10 mins |
| **P2 (Next Release)** | Switch `bpmn-modeler.development.js` to `bpmn-modeler.production.min.js` (and optionally bundle local offline fallbacks) to shrink load size from `1.71 MB` to `665 KB`. | `enterprise_process_ontology_studio.html` | 10 mins |
| **P3 (Repo Hygiene)** | Add a `README` / `COPYRIGHT_NOTICE.md` inside `BPMN/Camunda_BPMN_*` clarifying that Camunda course diagrams and `Camunda_2025-BPMN-Poster_EN_dark_24x18in.pdf` are third-party educational reference materials copyrighted by Camunda Services GmbH and are **not** licensed under the repository's GPL-3.0 code license. | `BPMN/README.md` | 10 mins |

---

## 8. Final Recommendation: Should You Keep GPL-3.0 or Add an Exception?

### 8.1 Keep GPL-3.0 as the Primary Application License? — **YES (Recommended)**
* **Zero Dependency Conflict:** All runtime and bundled dependencies (`bpmn-js`, `diagram-js`, `bpmn-moddle`, `bpmn-font`, Tailwind CSS) are 100% compatible with **GPL-3.0**. You do **not** need any additional commercial or third-party licenses to publish or distribute `v4.3`.
* **Protects the Core EKA Workbench:** GPL-3.0 guarantees that any hosted or redistributed fork of **Enterprise Process Ontology Studio** itself must remain open-source and share improvements back with the EKA community.

### 8.2 Do You Need a License Exception? — **Only One Optional Clarification (Data / Ontology Output Notice)**
* **No Technical GPL Exception Needed for `bpmn-js` or Tailwind:** Because GPL-3.0 is the stricter (copyleft) outer license and all dependencies are permissive/compatible, no linking exception is required.
* **Recommended EKA Ecosystem Clarification (Output & Schema Freedom):** To ensure enterprise architects and other open-source projects (including Apache-2.0 or MIT tools) can adopt your studio without fear of copyleft taint on their models, add a **one-paragraph clarification** in your `README.md` and `LICENSE` note stating:
  > *"Output & Data Clarification: BPMN 2.0 diagrams (`.bpmn`, `.xml`), project files (`.proj.json`), exported graphics (`.svg`, `.png`), and generated OWL/RDF ontologies (`.ttl`, `.rdf`) created using Enterprise Process Ontology Studio are user-generated data and are NOT subject to GPL-3.0 copyleft restrictions."*
* **Optional Future Consideration (`v5.0+`):** If you later extract the **OWL/RDF serialization engine** or **EKA core metamodel** into a standalone npm library meant to be embedded inside Apache-2.0/MIT applications, consider dual-licensing or releasing *that standalone library* under **Apache-2.0** while keeping the full **Enterprise Process Ontology Studio** workbench under **GPL-3.0**.