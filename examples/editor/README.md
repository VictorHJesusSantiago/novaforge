<div align="center">

[English](README.md) · [Português](README_PT.md) · [Español](README_ES.md)

# NovaForge Scene Editor Example

![Stack](https://img.shields.io/badge/Stack-NovaForge%20editor%20and%20runtime-005CA5?style=for-the-badge)

*Example application for the NovaForge visual editor connected to a live runtime scene. It demonstrates entity selection, viewport movement, schema-driven component inspection, and component editing.*

</div>

---


## 📑 Table of Contents

<details>
<summary>Click to expand / collapse this section</summary>

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Design Patterns Applied](#design-patterns-applied)
- [Project Structure](#project-structure)
- [System Modules](#system-modules)
- [Business Rules](#business-rules)
- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Data Model](#data-model)
- [System Flows](#system-flows)
- [Security](#security)
- [Installation & Execution](#installation-execution)
- [Automated Tests](#automated-tests)
- [Metrics & Monitoring](#metrics-monitoring)
- [Known Limitations](#known-limitations)

</details>


## 🌟 Overview

<details>
<summary>Click to expand / collapse this section</summary>

Example application for the NovaForge visual editor connected to a live runtime scene. It demonstrates entity selection, viewport movement, schema-driven component inspection, and component editing.

### Source README introduction

<details>
<summary>Original project notes</summary>

#### Original README introduction: NovaForge Editor

The visual editor (`@novaforge/editor`), running against a small real scene — a floor, three
falling crates, a ball, and a text label. Not a mock-up: every panel here is wired to a live
`@novaforge/runtime` `Game`.

```bash
npm install      # from the repository root
npm run dev --workspace @novaforge/example-editor
```

</details>


### 🎯 System Objectives

| Objective | Description |
|---|---|
| Component scope | Example application for the NovaForge visual editor connected to a live runtime scene. It demonstrates entity selection, viewport movement, schema-driven component inspection, and component editing. |
| Integration | Uses the package interfaces and dependencies documented by this component. |

</details>


## 🏗️ System Architecture

<details>
<summary>Click to expand / collapse this section</summary>

The component follows its package boundary and integrates with the parent repository through documented dependencies and contracts.

### Module Diagram

```mermaid
flowchart TB
  Caller["User or caller"] --> Component["NovaForge Scene Editor Example"]
  Component --> Core["Scene viewport"]
  Component --> Dependencies["Documented dependencies"]
```

### Architecture Layers

```mermaid
flowchart LR
  UI[Interface] --> App[Application] --> Core[Component] --> Ext[Dependencies]
```

</details>


## 🛠️ Technology Stack

<details>
<summary>Click to expand / collapse this section</summary>

<table>
<tr><th>Layer</th><th>Technology</th><th>Version</th><th>Purpose</th></tr>
<tr><td>Application</td><td>NovaForge editor and runtime, JavaScript/TypeScript, npm workspaces</td><td>See package manifest</td><td>Run this component</td></tr>
</table>

Verify exact versions in the manifest and existing build notes.

</details>


## 🎨 Design Patterns Applied

<details>
<summary>Click to expand / collapse this section</summary>

| Pattern | Where | Rationale |
|---|---|---|
| Component separation | Package modules | Keeps this package scope identifiable. |
| Input validation | Contract boundaries, where present | Rejects invalid values before processing. |

</details>


## 📁 Project Structure

<details>
<summary>Click to expand / collapse this section</summary>

```text
novaforge/examples/editor/
├── source code and package manifest
├── configuration and tests, when present
├── README.md
├── README_PT.md
└── README_ES.md
```

</details>


## 📦 System Modules

<details>
<summary>Click to expand / collapse this section</summary>

| Module | Responsibility |
|---|---|
| `Scene viewport` | Component responsibility identified in the package documentation. |
| `entity selection` | Component responsibility identified in the package documentation. |
| `transform editing` | Component responsibility identified in the package documentation. |
| `schema-driven inspector` | Component responsibility identified in the package documentation. |
| `component management` | Component responsibility identified in the package documentation. |

</details>


## 💼 Business Rules

<details>
<summary>Click to expand / collapse this section</summary>

| ID | Rule | Enforcement |
|---|---|---|
| BR-01 | Validate input against the component contract. | Relevant module or validator. |
| BR-02 | Use only documented integrations and configuration. | Package boundary. |

</details>


## ✅ Functional Requirements

<details>
<summary>Click to expand / collapse this section</summary>

| ID | Requirement | Priority | Status |
|---|---|---|---|
| FR-01 | Perform the primary workflow described in this README. | High | See implementation |
| FR-02 | Integrate through the documented package interfaces. | High | Documented |

</details>


## ⚡ Non-Functional Requirements

<details>
<summary>Click to expand / collapse this section</summary>

| ID | Category | Requirement | Target |
|---|---|---|---|
| NFR-01 | Compatibility | Use runtime versions declared by the manifest. | Package manifest |
| NFR-02 | Security | Keep credentials outside source files. | Environment configuration |

</details>


## 🗄️ Data Model

<details>
<summary>Click to expand / collapse this section</summary>

The data representation depends on this component. Its authoritative types and contracts are in the package source.

### Entity-Relationship Diagram

```mermaid
erDiagram
  COMPONENT ||--o{ INPUT : accepts
  COMPONENT ||--o{ RESULT : produces
  INPUT {
    string payload
  }
  RESULT {
    string status
  }
```

</details>


## 🔄 System Flows

<details>
<summary>Click to expand / collapse this section</summary>

The diagram shows a general component interaction; consult the package routes and operations for exact behavior.

```mermaid
sequenceDiagram
autonumber
actor Caller
participant Component
participant Dependency
Caller->>Component: Send input
Component->>Component: Validate and process
Component->>Dependency: Use documented contract, when needed
Dependency-->>Component: Result
Component-->>Caller: Response
```

</details>


## 🔐 Security

<details>
<summary>Click to expand / collapse this section</summary>

Review endpoints, credentials, and permissions before exposing this component.

### Implemented Controls

| Control | Implementation | Effect |
|---|---|---|
| Input validation | See package contracts | Limits malformed input. |
| Secret handling | External configuration, when applicable | Keeps deployment credentials out of source. |

### Known Security Limitations

> [!WARNING]
> Security also depends on the parent application and its deployment boundary.

</details>


## 🚀 Installation & Execution

<details>
<summary>Click to expand / collapse this section</summary>

### Prerequisites

NovaForge editor and runtime, JavaScript/TypeScript, npm workspaces

### Build

```sh
Run from the NovaForge repository root: npm install
```

### Execution

```sh
Run from the NovaForge repository root: npm install
npm run dev --workspace @novaforge/example-editor
```

Run commands from this package directory unless a command says to use the parent workspace.

</details>


## 🧪 Automated Tests

<details>
<summary>Click to expand / collapse this section</summary>

Use the test commands documented by this package or its parent workspace. Documented test commands were not run as part of this README update.

### Test Architecture

Inspect this package and parent workspace test folders for suite boundaries.

</details>


## 📊 Metrics & Monitoring

<details>
<summary>Click to expand / collapse this section</summary>

| Signal | Source |
|---|---|
| Runtime status | Process output or health endpoint, if present |
| Test results | Package test reports, if present |
| Diagnostics | Application logs |

</details>


## ⚠️ Known Limitations

<details>
<summary>Click to expand / collapse this section</summary>

> [!IMPORTANT]
> This page covers the component, not every capability of its parent repository.

| Category | Issue | Status |
|---|---|---|
| Integration | External services may require environment-specific settings. | Verify locally |
| Scope | Shared behavior is documented by the parent project. | Intentional |

> [!TIP]
> Review the parent README and package manifest before deployment.

</details>


---

### What you can do

- **Select** an entity by clicking it in the scene tree or in the viewport.
- **Move** it by dragging in the viewport once selected.
- **Edit** any field in the inspector — every control there is generated from the component's
  schema, not hand-written per component.
- **Add or remove components** from the inspector's component list.
- **Undo/redo** every edit, including drags (one drag is one undo step) and deletions (which
  restore the exact prior values, not factory defaults).
- **Play** to let physics run; **Stop** to discard the run and return to exactly the scene you
  had before pressing Play; **Step** to advance one fixed physics step at a time while paused.
- **Save** downloads the scene as JSON; **Load** reopens one.
- **Drop an image** onto the asset panel at the bottom to load a texture — or to hot-reload one
  under an id already in use by a sprite, with no code change and no reload.

### What this is not

A pixel-perfect Godot clone. Entity picking is nearest-centre-within-a-radius, not per-shape hit
testing; there is no entity hierarchy (every entity is a sibling in the scene tree); a physics
shape's vertices are shown, not edited, in the inspector. Each of these is a stated, deliberate
scope boundary — see the doc comments in `@novaforge/editor`'s source for the reasoning behind
each one.


---

<div align="center">

### NovaForge Scene Editor Example

*Component documentation*

</div>
