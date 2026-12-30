<div align="center">

[English](README.md) · [Português](README_PT.md) · [Español](README_ES.md)

# NovaForge Breakout Example

![Stack](https://img.shields.io/badge/Stack-NovaForge%20runtime-005CA5?style=for-the-badge)

*Playable Breakout example built on the NovaForge runtime. The existing guide documents paddle movement, ball launch, pause, a statistics panel, and gamepad input.*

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

Playable Breakout example built on the NovaForge runtime. The existing guide documents paddle movement, ball launch, pause, a statistics panel, and gamepad input.

### Source README introduction

<details>
<summary>Original project notes</summary>

#### Original README introduction: Breakout

A complete small game on the NovaForge runtime, and the thing to read first if you want to know
what using this engine actually feels like.

```bash
npm install      # from the repository root
npm run dev      # serves this example at http://localhost:5173
```

| Control | Action |
| --- | --- |
| <kbd>&larr;</kbd> <kbd>&rarr;</kbd> or <kbd>A</kbd> <kbd>D</kbd> | Move the paddle |
| <kbd>Space</kbd> | Launch the ball, and restart after a game over |
| <kbd>Esc</kbd> | Pause |
| <kbd>F3</kbd> | Toggle the stats panel |

A gamepad works too — left stick and the south face button.

---

</details>


### 🎯 System Objectives

| Objective | Description |
|---|---|
| Component scope | Playable Breakout example built on the NovaForge runtime. The existing guide documents paddle movement, ball launch, pause, a statistics panel, and gamepad input. |
| Integration | Uses the package interfaces and dependencies documented by this component. |

</details>


## 🏗️ System Architecture

<details>
<summary>Click to expand / collapse this section</summary>

The component follows its package boundary and integrates with the parent repository through documented dependencies and contracts.

### Module Diagram

```mermaid
flowchart TB
  Caller["User or caller"] --> Component["NovaForge Breakout Example"]
  Component --> Core["Game scene"]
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
<tr><td>Application</td><td>NovaForge runtime, JavaScript/TypeScript, npm workspaces</td><td>See package manifest</td><td>Run this component</td></tr>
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
novaforge/examples/breakout/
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
| `Game scene` | Component responsibility identified in the package documentation. |
| `paddle and ball controls` | Component responsibility identified in the package documentation. |
| `pause and statistics controls` | Component responsibility identified in the package documentation. |
| `gamepad support` | Component responsibility identified in the package documentation. |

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

NovaForge runtime, JavaScript/TypeScript, npm workspaces

### Build

```sh
Run from the NovaForge repository root: npm install
```

### Execution

```sh
Run from the NovaForge repository root: npm install
npm run dev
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

### What it exercises

This is not a demo written against a mocked-out engine. It runs the real thing:

- **The ECS.** Bricks, the ball, the paddle and the HUD labels are all entities; the game logic
  is seven systems totalling under 200 lines.
- **The physics engine.** Every bounce is the SAT narrowphase and the impulse solver, not a
  hand-written `if (ball.x < wall.x)`. The bricks are static bodies, the paddle is kinematic, the
  ball is dynamic with restitution 1, and the loss condition is a trigger volume.
- **The scene stack.** Pause pushes a scene on top of the level rather than replacing it, so
  resuming is instant and keeps every entity alive.
- **Action maps.** Nothing in the game reads a key code. Rebinding would touch one file.
- **The draw list.** The HUD is drawn through the same pipeline as the game, on a higher layer.

### No assets required

The whole game draws with shape primitives, so there is no art to load. Sounds *are* declared in
the scene's manifest but the `assets/sounds/` directory is empty — the mixer falls back to silence
for anything that fails to load (Invariant A1), which is exactly the behaviour that keeps a game
editable while its assets are still missing. Drop `brick.wav` and `lose.wav` in there and they
start playing with no code change.

### Things worth reading

- [`src/scenes/play-scene.js`](src/scenes/play-scene.js) — system ordering, and why each system
  sits where it does relative to the physics step. This is the part of ECS work that is easy to
  get subtly wrong.
- [`src/systems/ball.js`](src/systems/ball.js) — the two corrections every breakout needs: pinning
  the ball to a constant speed, and refusing to let it settle into a near-horizontal path.
- [`src/systems/bricks.js`](src/systems/bricks.js) — reacting to buffered contact events, and why
  destroying the brick a frame later is the right trade.
- [`src/config.js`](src/config.js) — every tunable in one place, which is what the editor's
  inspector will eventually edit.


---

<div align="center">

### NovaForge Breakout Example

*Component documentation*

</div>
