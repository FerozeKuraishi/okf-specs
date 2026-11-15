---
type: module-context
title: "<Module Name> — Co-Located Agent Context Card"
description: "Fast-loading local memory card for coding agents operating in src/<domain-or-module>/. Summarizes boundaries, entrypoints, invariants, active decisions, and local commands."
resource: "src/<domain-or-module>/"
aidlc:
  phase: "build"
  module_status: "active" # scaffolding | active | stable | frozen | deprecated
  commands:
    typecheck: "<e.g., pnpm --filter <module> typecheck>"
    lint: "<e.g., pnpm --filter <module> lint>"
    test_unit: "<e.g., pnpm --filter <module> test:unit>"
    test_integration: "<e.g., pnpm --filter <module> test:int>"
active_constraints:
  - "INV-BIZ-01: Terminal entity states (COMPLETED, FAILED) are immutable."
  - "CONST-ADR-001-01: Never perform external HTTP calls inside an open DB transaction."
  - "TD-01: Do not copy legacy polling logic in legacyPoller.ts."
sources:
  - "./product-spec.okf.md"
  - "./solution-design.okf.md"
  - "./interface-contract.okf.md"
  - "./data-schema.okf.md"
  - "./tech-debt.okf.md"
tags:
  - module-context
  - agent-memory
  - co-located
  - phase-3
  - build
generated.at: "2026-11-15T00:00:00Z"
---

# `<Module Name>` — Co-Located Agent Context Card

> **AGENT READ-FIRST DIRECTIVE:**
> You are inside `src/<domain-or-module>/`. Read this file **before** reading or editing source files in this directory. It gives you the complete local mental model and guardrails in <200 lines.

---

## 1. Module Purpose & Bounded Context

* **What This Module Owns:** <1–2 sentences describing the exact domain responsibility and state owned by `src/<domain-or-module>/`.>
* **What This Module Explicitly Does NOT Own:** <Boundaries owned by neighboring modules so agents don't leak logic across domains.>
* **Upstream Product Value Link:** Implements [`./product-spec.okf.md`](./product-spec.okf.md) (`REQ-01`, `KPI-01`).

---

## 2. Public Surface Area & Entrypoints

> External modules may **ONLY** import from the public barrel/interface files listed below. Deep imports into `domain/` or `infrastructure/` from outside this folder are forbidden.

| Entrypoint File | Exported Symbol(s) | Consumer Type | Contract Reference |
| :--- | :--- | :--- | :--- |
| `src/<module>/index.ts` | `<ModuleFacade>`, `<PublicDTOs>` | Internal sibling modules | `solution-design.okf.md#33` |
| `src/<module>/api/routes.ts` | `registerRoutes()` | HTTP API Server | `interface-contract.okf.md#EP-01` |
| `src/<module>/events/consumer.ts` | `handleInboundEvent()` | Async Worker Runtime | `interface-contract.okf.md#EVT-01` |

---

## 3. Co-Located File Map

```text
src/<domain-or-module>/
├── index.ts                          # Public module entrypoint (ONLY allowed import target)
├── api/                              # Transport controllers & request/response DTO validation
├── application/                      # Use-case command/query handlers & port interfaces
├── domain/                           # Pure domain entities, value objects, domain events & invariants
├── infrastructure/                   # DB repositories, outbox relay, external HTTP adapters
├── __tests__/                        # Co-located unit, contract, and integration tests
├── module-context.okf.md             # [THIS FILE] Fast agent orientation & invariants
├── product-spec.okf.md               # Why, Value KPIs, Personas & Acceptance Criteria
├── solution-design.okf.md            # C1–C4 Architecture & NFRs
├── interface-contract.okf.md         # API & Event schemas
├── data-schema.okf.md                # DB tables, ER diagram & data invariants
├── tech-debt.okf.md                  # Active trade-offs & containment rules
├── build-plan.okf.md                 # Active agent work units & handoff state
├── test-spec.okf.md                  # Verification matrix & quality gates
├── live-ops.okf.md                   # Telemetry, SLOs & runbooks
├── decisions/                        # Module-scoped MADR records
└── diagrams/                         # Paired .excalidraw.md visual boards
```

---

## 4. Non-Negotiable Local Rules for Coding Agents

1. **Domain Purity (`domain/`):** Zero I/O, zero framework decorators, zero database or HTTP imports inside `domain/`.
2. **Transaction Boundary (`application/`):** Only Use-Case handlers in `application/` may open/commit a Unit of Work, and they must write both entity changes and outbox events atomically (`INV-DATA-03`).
3. **Active MADR Constraints:**
   - `CONST-ADR-001-01`: <Summary of rule from `decisions/adr-001-*.okf.md`>
4. **Tech Debt Containment:**
   - `TD-01`: <Summary of containment rule from `tech-debt.okf.md`>

---

## 5. Local Verification Commands (Run Before Completing Any Task)

```bash
# 1. Typecheck & static analysis
<e.g., pnpm --filter <module> typecheck>

# 2. Lint & architectural boundary check
<e.g., pnpm --filter <module> lint>

# 3. Run unit & contract tests
<e.g., pnpm --filter <module> test:unit>

# 4. Run database/integration tests
<e.g., pnpm --filter <module> test:int>
```
