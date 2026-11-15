---
type: bundle-index
title: "<Project or Service Name> — AIDLC Knowledge Bundle"
description: "Root Open Knowledge Format (OKF v0.2) registry mapping all co-located product, architecture, decision, build, test, and live-ops specs across the repository."
okf_version: "0.2"
version: "0.1.0"
aidlc:
  current_phase: "build" # discovery | architecture | build | test | live
  governance_mode: "human-gated" # human-gated | agent-autonomous | hybrid
  last_synced_commit: "<git-sha>"
generated.at: "2026-11-15T00:00:00Z"
tags:
  - okf-root
  - aidlc
  - index
entries:
  # Phase 1: Product Owner & Discovery
  - src/<domain>/product-spec.okf.md
  # Phase 2: Architecture, Decisions (MADR), Contracts & Tech Debt
  - src/<domain>/solution-design.okf.md
  - src/<domain>/decisions/adr-001-<slug>.okf.md
  - src/<domain>/interface-contract.okf.md
  - src/<domain>/data-schema.okf.md
  - src/<domain>/tech-debt.okf.md
  # Phase 3: Agentic Build, Test & Live Operations
  - src/<domain>/module-context.okf.md
  - src/<domain>/build-plan.okf.md
  - src/<domain>/test-spec.okf.md
  - src/<domain>/live-ops.okf.md
  # Visual Diagram Companion Boards
  - src/<domain>/diagrams/<flow-name>.excalidraw.md
---

# <Project or Service Name> — AIDLC OKF Registry

> **Purpose for Agents & Humans:** This file is the root entrypoint (`index.md`) of the repository's Open Knowledge Format (`okf.md`) bundle. Every `*.okf.md` file is **co-located directly alongside the source code it governs** so agents always have local business, architectural, and operational context in the same directory they read and edit.

---

## 1. Co-Located Repository Topology

```text
<repo-root>/
├── index.md                                      # Root OKF v0.2 Registry & AIDLC State Map (this file)
├── decisions/                                    # Cross-cutting repo-wide MADR decisions (Business/Arch/Tech)
│   └── adr-000-use-okf-aidlc.okf.md
└── src/
    └── <module-or-domain>/                       # Direct Co-Location: Context lives next to code
        ├── <source-files>.ts|py|go|rs            # Production implementation files
        ├── product-spec.okf.md                   # [Phase 1] Why, Value, Personas, Flows & Acceptance Criteria
        ├── solution-design.okf.md                # [Phase 2] C1-C4 Architecture, NFRs & Component Boundaries
        ├── interface-contract.okf.md             # [Phase 2] APIs, Events, Payloads, SLAs & Sequence Flows
        ├── data-schema.okf.md                    # [Phase 2] ER Diagrams, Tables, Invariants & PII Rules
        ├── tech-debt.okf.md                      # [Phase 2/3] Active shortcuts, interest cost & agent guardrails
        ├── module-context.okf.md                 # [Phase 3 - Build] Local Agent Memory Card & Invariants
        ├── build-plan.okf.md                     # [Phase 3 - Build] Atomic agent work units & handoff state
        ├── test-spec.okf.md                      # [Phase 3 - Test] Traceable test matrix, fixtures & evals
        ├── live-ops.okf.md                       # [Phase 3 - Live] Telemetry, SLOs, Runbooks & Value KPI loop
        ├── decisions/
        │   └── adr-001-<decision-slug>.okf.md    # [Phase 2] Module-scoped MADR Decision Record
        └── diagrams/
            └── <diagram-name>.excalidraw.md      # [All Phases] Human + Agent Dual-Layer Visual Board
```

---

## 2. AIDLC Traceability Graph

```mermaid
flowchart LR
    subgraph P1["Phase 1: Product & Value"]
        PS["product-spec.okf.md<br/>(Why, Value, Personas, Flows)"]
    end

    subgraph P2["Phase 2: Architecture & Governance"]
        SD["solution-design.okf.md<br/>(C1–C4, NFRs)"]
        ADR["decision-record.okf.md<br/>(MADR: Business / Arch / Tech)"]
        IC["interface-contract.okf.md<br/>(APIs, Events, Schemas)"]
        DS["data-schema.okf.md<br/>(DB, ER, Invariants)"]
        TD["tech-debt.okf.md<br/>(Trade-offs & Guardrails)"]
    end

    subgraph P3["Phase 3: Agentic Build, Test & Live"]
        MC["module-context.okf.md<br/>(Co-located Agent Memory)"]
        BP["build-plan.okf.md<br/>(Work Units & Gates)"]
        TS["test-spec.okf.md<br/>(Acceptance & Contract Tests)"]
        LO["live-ops.okf.md<br/>(SLOs, Runbooks, Value KPIs)"]
    end

    PS --> SD
    PS --> ADR
    SD --> IC
    SD --> DS
    ADR --> TD
    SD --> MC
    IC --> MC
    DS --> MC
    TD --> MC
    MC --> BP
    PS --> TS
    IC --> TS
    BP --> TS
    TS --> LO
    LO -. "Value & Drift Feedback" .-> PS
    LO -. "New Debt / Incidents" .-> TD
```

---

## 3. Active Module Registry

| Domain / Module Path | Phase | Product Spec | Solution & Contracts | Build & Context | Test & Live Ops | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `src/<domain>/` | `build` | `product-spec.okf.md` | `solution-design.okf.md`<br/>`interface-contract.okf.md`<br/>`data-schema.okf.md` | `module-context.okf.md`<br/>`build-plan.okf.md` | `test-spec.okf.md`<br/>`live-ops.okf.md` | `in-progress` |

---

## 4. Agent Operating Protocol

1. **Before Reading or Writing Code in `src/<module>/`:**
   - Read `src/<module>/module-context.okf.md` first for boundaries, invariants, and active constraints.
   - Check `src/<module>/tech-debt.okf.md` and `src/<module>/decisions/*.okf.md` so you do not violate architectural decisions or copy deprecated patterns.
2. **When Implementing Features:**
   - Trace every code change to a work unit in `build-plan.okf.md` and an acceptance criterion in `product-spec.okf.md`.
   - Enforce contract schemas in `interface-contract.okf.md` and data invariants in `data-schema.okf.md`.
3. **Before Marking Work Complete:**
   - Execute all verification gates in `test-spec.okf.md`.
   - Update `module-context.okf.md`, `build-plan.okf.md`, and `generated.at` timestamps in modified `*.okf.md` files.
   - Keep inline `mermaid` blocks synchronized with any linked `.excalidraw.md` visual boards.
