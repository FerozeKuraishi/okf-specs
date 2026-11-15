---
type: diagram-board
title: "<Diagram Name> — Dual-Layer Visual & Semantic Board"
description: "Human-and-agent compatible diagram file combining canonical Mermaid semantics (Lucid/Excalidraw importable) with an embedded Excalidraw whiteboard canvas."
resource: "src/<domain-or-module>/"
excalidraw-plugin: parsed
diagram_metadata:
  category: "sequence" # journey-map | business-flow | sequence | data-flow | c1-context | c2-container | c3-component | c4-code | er-diagram
  parent_spec: "../product-spec.okf.md"
  sync_status: "synced" # synced | mermaid-updated | canvas-updated
sources:
  - "../product-spec.okf.md"
  - "../solution-design.okf.md"
tags:
  - excalidraw
  - diagram
  - mermaid
  - lucid-compatible
  - okf
generated.at: "2026-11-15T00:00:00Z"
---

# <Diagram Name> — Dual-Layer Visual & Semantic Board

> **How Humans & Agents Collaborate on This File:**
> 1. **For Agents:** Read and edit **Section 1 (Canonical Mermaid Source)** and **Section 2 (Semantic Node-to-Code Mapping)**. When updating the Mermaid block, set `diagram_metadata.sync_status` to `mermaid-updated` (or regenerate the Excalidraw elements in Section 3).
> 2. **For Humans (Excalidraw / Lucidchart / Gliffy):**
>    - **Excalidraw (VS Code / Obsidian / Web):** Open this `.excalidraw.md` file directly, or use **Mermaid to Excalidraw** with the block in Section 1.
>    - **Lucidchart:** Copy the Mermaid block in Section 1 and use **Insert → Mermaid** on your Lucid board.

---

## 1. Canonical Semantic Layer (Mermaid Source of Truth)

```mermaid
flowchart LR
    A["[PER-01] User / Caller"] -->|1. Request (EP-01)| B("API Controller<br/>src/<module>/api/")
    B -->|2. Command| C("Use-Case Handler<br/>src/<module>/application/")
    C -->|3. Enforce Invariants| D{"Domain Aggregate<br/>src/<module>/domain/"}
    D -->|4. Atomic TX + Outbox| E[("PostgreSQL<br/>TBL-01 & TBL-02")]
    E -.->|5. Async Relay (EVT-01)| F[["Event Broker"]]
```

---

## 2. Semantic Node-to-Code & Spec Mapping

| Node ID | Label | Spec Reference | Co-Located Code Path | Notes / Invariants |
| :--- | :--- | :--- | :--- | :--- |
| `A` | User / Caller | `product-spec.okf.md#PER-01` | — | Initiates flow |
| `B` | API Controller | `interface-contract.okf.md#EP-01` | `src/<module>/api/controller.ts` | Enforces `Idempotency-Key` |
| `C` | Use-Case Handler | `solution-design.okf.md#33` | `src/<module>/application/commandHandler.ts` | Owns transaction boundary |
| `D` | Domain Aggregate | `product-spec.okf.md#INV-BIZ-01` | `src/<module>/domain/entity.ts` | Pure business rules |
| `E` | PostgreSQL | `data-schema.okf.md#TBL-01` | `src/<module>/infrastructure/db/repository.ts` | Optimistic lock + Outbox |
| `F` | Event Broker | `interface-contract.okf.md#EVT-01` | `src/<module>/infrastructure/db/outboxRelay.ts` | At-least-once delivery |

---

## Text Elements
User / Caller ^nodeA
API Controller ^nodeB
Use-Case Handler ^nodeC
Domain Aggregate ^nodeD
PostgreSQL (TBL-01) ^nodeE

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    {
      "id": "rect-nodeA",
      "type": "rectangle",
      "x": 80,
      "y": 160,
      "width": 160,
      "height": 70,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "#a5d8ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": { "type": 3 },
      "seed": 1001,
      "version": 1,
      "versionNonce": 2001,
      "isDeleted": false,
      "boundElements": [
        { "type": "text", "id": "nodeA" },
        { "id": "arrow-AB", "type": "arrow" }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "nodeA",
      "type": "text",
      "x": 105,
      "y": 182,
      "width": 110,
      "height": 25,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1002,
      "version": 1,
      "versionNonce": 2002,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "User / Caller",
      "rawText": "User / Caller",
      "fontSize": 18,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect-nodeA",
      "originalText": "User / Caller",
      "lineHeight": 1.25
    },
    {
      "id": "rect-nodeB",
      "type": "rectangle",
      "x": 320,
      "y": 160,
      "width": 180,
      "height": 70,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#b2f2bb",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": { "type": 3 },
      "seed": 1003,
      "version": 1,
      "versionNonce": 2003,
      "isDeleted": false,
      "boundElements": [
        { "type": "text", "id": "nodeB" },
        { "id": "arrow-AB", "type": "arrow" }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "nodeB",
      "type": "text",
      "x": 345,
      "y": 182,
      "width": 130,
      "height": 25,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1004,
      "version": 1,
      "versionNonce": 2004,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "API Controller",
      "rawText": "API Controller",
      "fontSize": 18,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect-nodeB",
      "originalText": "API Controller",
      "lineHeight": 1.25
    },
    {
      "id": "arrow-AB",
      "type": "arrow",
      "x": 240,
      "y": 195,
      "width": 80,
      "height": 0,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": { "type": 2 },
      "seed": 1005,
      "version": 1,
      "versionNonce": 2005,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [[0, 0], [80, 0]],
      "lastCommittedPoint": null,
      "startBinding": { "elementId": "rect-nodeA", "focus": 0, "gap": 4 },
      "endBinding": { "elementId": "rect-nodeB", "focus": 0, "gap": 4 },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    }
  ],
  "appState": {
    "gridSize": 20,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```
%%
