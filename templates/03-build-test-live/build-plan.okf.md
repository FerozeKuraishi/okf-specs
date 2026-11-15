---
type: build-plan
title: "<Feature / Module Name> — Agentic Build Plan & Handoff State"
description: "Decomposes Product & Solution specs into atomic, dependency-ordered agent work units with explicit human approval gates and session handoff tracking."
resource: "src/<domain-or-module>/"
aidlc:
  phase: "build"
  status: "in-progress" # planned | in-progress | blocked | awaiting-approval | completed
  active_work_unit: "WU-02"
  assigned_agent_role: "backend-builder"
  last_updated_by: "<agent-id or human-handle>"
work_units:
  - id: "WU-01"
    title: "Domain Model & Invariant Unit Tests"
    status: "completed" # pending | in-progress | awaiting-gate | completed | blocked
    traces_to: ["REQ-01", "INV-BIZ-01"]
    depends_on: []
  - id: "WU-02"
    title: "Database Migration & Repository Adapter"
    status: "in-progress"
    traces_to: ["TBL-01", "TBL-02", "INV-DATA-03"]
    depends_on: ["WU-01"]
  - id: "WU-03"
    title: "API Endpoint & Idempotency Middleware"
    status: "pending"
    traces_to: ["EP-01", "AC-01.1", "AC-01.2"]
    depends_on: ["WU-02"]
sources:
  - "./product-spec.okf.md"
  - "./solution-design.okf.md"
  - "./interface-contract.okf.md"
  - "./data-schema.okf.md"
  - "./module-context.okf.md"
tags:
  - build-plan
  - aidlc-state
  - agent-handoff
  - phase-3
  - build
generated.at: "2026-11-15T00:00:00Z"
---

# <Feature / Module Name> — Agentic Build Plan & Handoff State

> **AGENT EXECUTION PROTOCOL:**
> 1. Work on **one Work Unit (`WU-XX`) at a time** in dependency order.
> 2. Never cross a `[HUMAN GATE]` without explicit sign-off recorded in Section 3.
> 3. Before ending your turn or handing off to another agent, update **Section 4 (Session Handoff Log)** and the YAML frontmatter `active_work_unit` and `generated.at`.

---

## 1. Work Unit Dependency & Execution Graph

```mermaid
flowchart LR
    WU1["WU-01: Domain Core & Invariants<br/>[COMPLETED]"] --> WU2["WU-02: DB Schema & Repository<br/>[IN PROGRESS]"]
    WU2 --> Gate1{"🔒 Human Gate 1:<br/>Schema & Migration Review"}
    Gate1 --> WU3["WU-03: API Handler & Idempotency<br/>[PENDING]"]
    WU3 --> WU4["WU-04: Outbox Worker & Telemetry<br/>[PENDING]"]
    WU4 --> Gate2{"🔒 Human Gate 2:<br/>E2E & Release Readiness"}
```

---

## 2. Atomic Work Units

### `WU-01`: Domain Model & Invariant Unit Tests
* **Status:** `completed`
* **Traces To:** `REQ-01`, `INV-BIZ-01`, `solution-design.okf.md#34`
* **Target Files to Create / Modify:**
  * `src/<module>/domain/entity.ts`
  * `src/<module>/domain/errors.ts`
  * `src/<module>/__tests__/entity.unit.test.ts`
* **Implementation Instructions for Agent:**
  * Implement pure aggregate state transitions (`PENDING -> COMPLETED | FAILED`).
  * Enforce `INV-BIZ-01` (reject mutations on terminal states) and `INV-DATA-01` (integer minor units only).
* **Completion Gate Criteria:**
  * [x] Zero framework/DB imports in `domain/`.
  * [x] `test-spec.okf.md#TC-01` passes with 100% branch coverage on state transitions.

---

### `WU-02`: Database Migration & Repository Adapter
* **Status:** `in-progress`
* **Traces To:** `data-schema.okf.md#TBL-01`, `TBL-02`, `INV-DATA-03`
* **Depends On:** `WU-01`
* **Target Files to Create / Modify:**
  * `src/<module>/infrastructure/db/migrations/001_create_tables.sql`
  * `src/<module>/infrastructure/db/repository.ts`
  * `src/<module>/__tests__/repository.int.test.ts`
* **Implementation Instructions for Agent:**
  * Create migration matching `TBL-01` and `TBL-02` with composite index `idx_entities_tenant_created`.
  * Implement `save()` using optimistic locking (`WHERE id = $1 AND version = $2`) and atomic outbox insertion (`INV-DATA-03`).
* **Completion Gate Criteria:**
  * [ ] Migration applies and rolls back cleanly in local test container.
  * [ ] `test-spec.okf.md#TC-02` (concurrent optimistic lock test) passes.
  * [ ] **Requires `HUMAN-GATE-01` approval** before proceeding to `WU-03`.

---

### `WU-03`: API Endpoint, Validation & Idempotency
* **Status:** `pending`
* **Traces To:** `interface-contract.okf.md#EP-01`, `AC-01.1`, `AC-01.2`
* **Depends On:** `WU-02` (`HUMAN-GATE-01`)
* **Target Files to Create / Modify:**
  * `src/<module>/application/commandHandler.ts`
  * `src/<module>/api/controller.ts`
  * `src/<module>/__tests__/api.contract.test.ts`
* **Implementation Instructions for Agent:**
  * Wire `POST /v1/<resource>` matching request/response/error schemas in `interface-contract.okf.md#EP-01`.
  * Enforce `Idempotency-Key` header check before invoking use-case handler.
* **Completion Gate Criteria:**
  * [ ] Contract test `test-spec.okf.md#TC-03` verifies `201`, `200` replay, `409` conflict, and `422` policy violation responses.

---

## 3. Human Approval Gates

| Gate ID | Checkpoint Scope | Required Reviewer | Status | Sign-off Timestamp & Notes |
| :--- | :--- | :--- | :--- | :--- |
| `HUMAN-GATE-01` | Review SQL migration & index plan (`WU-02`) | `<DBA / Tech Lead>` | `pending` | — |
| `HUMAN-GATE-02` | Pre-production readiness & SLO verification | `<Product Owner / Architect>` | `pending` | — |

---

## 4. Multi-Agent Session Handoff Log (Context Continuity)

| Timestamp (UTC) | Agent / Human | Work Unit | What Was Done | Next Exact Step / Blocker |
| :--- | :--- | :--- | :--- | :--- |
| `2026-11-15T08:00:00Z` | `agent:architect` | `WU-01` | Scaffolded domain aggregate and passed `TC-01` unit tests. | Start `WU-02`: write SQL migration in `migrations/001_create_tables.sql`. |
| `2026-11-15T08:45:00Z` | `agent:builder` | `WU-02` | Wrote SQL migration; currently implementing `repository.ts` optimistic lock check. | Finish `repository.int.test.ts` and request `HUMAN-GATE-01`. |
