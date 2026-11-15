---
type: process-playbook
title: "AIDLC + OKF (okf.md) Co-Located Engineering Specification & Template Catalog"
description: "Master reference guide for running an AI-Driven Development Lifecycle (AIDLC) where all product, architecture, decision, build, test, and live-ops context lives next to source code as OKF v0.2 files."
okf_version: "0.2"
version: "1.0.0"
tags:
  - aidlc
  - okf
  - templates
  - playbook
generated.at: "2026-11-15T00:00:00Z"
---

# AIDLC + OKF (`okf.md`) Engineering Playbook & Template Catalog

This repository contains the complete set of **Open Knowledge Format (`okf.md` v0.2)** templates designed for an **AI-Driven Development Lifecycle (AIDLC)** where context lives **directly alongside the source code** (`src/<module>/*.okf.md`).

---

## 1. Complete Template Catalog

| Lifecycle Phase | Template File | OKF `type` | Co-Located Target Path | Primary Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Root Registry** | [`templates/index.md`](./templates/index.md) | `bundle-index` | `<repo-root>/index.md` | Root OKF v0.2 manifest & AIDLC state map |
| **1. Product & Value** | [`templates/01-product/product-spec.okf.md`](./templates/01-product/product-spec.okf.md) | `product-spec` | `src/<module>/product-spec.okf.md` | The *Why*, Value Statements, KPIs, Personas, Usage Scenarios, Acceptance Criteria (`AC-*`), & Journey/Business/Sequence/Data flows |
| **2. Architecture** | [`templates/02-architecture/solution-design.okf.md`](./templates/02-architecture/solution-design.okf.md) | `solution-design` | `src/<module>/solution-design.okf.md` | C1–C4 Architecture diagrams, Quality Attributes (`NFR-*`), Component Boundaries & Code Mapping |
| **2. Architecture** | [`templates/02-architecture/decision-record.okf.md`](./templates/02-architecture/decision-record.okf.md) | `decision` | `src/<module>/decisions/adr-NNN-<slug>.okf.md` | MADR + OKF Decision Records for `business`, `architecture`, and `technical` decisions + agent constraints |
| **2. Architecture** | [`templates/02-architecture/tech-debt.okf.md`](./templates/02-architecture/tech-debt.okf.md) | `tech-debt` | `src/<module>/tech-debt.okf.md` | Intentional trade-offs (`TD-*`), principal vs. interest cost, remediation triggers, and containment guardrails so agents never copy shortcuts |
| **2. Architecture** | [`templates/02-architecture/interface-contract.okf.md`](./templates/02-architecture/interface-contract.okf.md) | `interface-contract` | `src/<module>/interface-contract.okf.md` | Sync APIs (`EP-*`), Async Events (`EVT-*`), payloads, idempotency, error taxonomy & sequence flows |
| **2. Architecture** | [`templates/02-architecture/data-schema.okf.md`](./templates/02-architecture/data-schema.okf.md) | `data-schema` | `src/<module>/data-schema.okf.md` | ER diagrams (`erDiagram`), DB tables (`TBL-*`), indexes, data invariants (`INV-DATA-*`), and PII rules |
| **3. Build** | [`templates/03-build-test-live/module-context.okf.md`](./templates/03-build-test-live/module-context.okf.md) | `module-context` | `src/<module>/module-context.okf.md` | Fast-loading "Agent Memory Card" (<200 lines) read first by any agent entering `src/<module>/` |
| **3. Build** | [`templates/03-build-test-live/build-plan.okf.md`](./templates/03-build-test-live/build-plan.okf.md) | `build-plan` | `src/<module>/build-plan.okf.md` | Atomic agent work units (`WU-*`), human approval gates (`HUMAN-GATE-*`), and multi-session handoff log |
| **3. Test** | [`templates/03-build-test-live/test-spec.okf.md`](./templates/03-build-test-live/test-spec.okf.md) | `test-spec` | `src/<module>/test-spec.okf.md` | Verification matrix (`TC-*`), unit/integration/contract/NFR tests, deterministic fixtures & agent evals |
| **3. Live** | [`templates/03-build-test-live/live-ops.okf.md`](./templates/03-build-test-live/live-ops.okf.md) | `live-ops` | `src/<module>/live-ops.okf.md` | SLIs/SLOs (`SLO-*`), OpenTelemetry metrics/logs/traces, feature flags, incident runbooks & Value Realization loop back to `KPI-*` |
| **All Phases (Visuals)** | [`templates/diagrams/diagram-board.excalidraw.md`](./templates/diagrams/diagram-board.excalidraw.md) | `diagram-board` | `src/<module>/diagrams/<name>.excalidraw.md` | Dual-layer visual board: Canonical Mermaid (for agents & Lucid/Excalidraw import) + embedded Excalidraw JSON canvas |

---

## 2. Deterministic ID & Cross-Reference System

Every template uses standardized semantic IDs so both humans and agents can grep and verify traceability across the entire lifecycle:

* **`KPI-XX`** *(defined in `product-spec.okf.md`, verified in `live-ops.okf.md`)*: Quantifiable business/customer value metric.
* **`PER-XX`** *(defined in `product-spec.okf.md`)*: Beneficiary persona or system actor.
* **`REQ-XX` / `AC-XX.Y`** *(defined in `product-spec.okf.md`, tested in `test-spec.okf.md`)*: Functional requirement & Given/When/Then acceptance criterion.
* **`INV-BIZ-XX` / `INV-DATA-XX`** *(defined in `product-spec.okf.md` & `data-schema.okf.md`)*: Non-negotiable business and data integrity invariants.
* **`NFR-XX`** *(defined in `solution-design.okf.md`, monitored via `SLO-XX` in `live-ops.okf.md`)*: Quality attribute / non-functional target.
* **`ADR-NNN` / `CONST-ADR-NNN-XX`** *(defined in `decision-record.okf.md`)*: MADR decision and its machine-enforced agent constraint.
* **`TD-XX`** *(defined in `tech-debt.okf.md`)*: Contained technical debt item and its remediation trigger.
* **`EP-XX` / `EVT-XX` / `TBL-XX`** *(defined in `interface-contract.okf.md` & `data-schema.okf.md`)*: API endpoint, async event, and database table contracts.
* **`WU-XX` / `HUMAN-GATE-XX`** *(defined in `build-plan.okf.md`)*: Atomic agent work unit and human review checkpoint.
* **`TC-XX` / `EVAL-XX`** *(defined in `test-spec.okf.md`)*: Automated test case and AI evaluation rubric.
