---
type: test-spec
title: "<Module / Feature Name> — Agentic Test & Verification Specification"
description: "Co-located verification matrix mapping Product Acceptance Criteria, Interface Contracts, Data Invariants, and NFRs to executable unit, integration, contract, and E2E tests."
resource: "src/<domain-or-module>/__tests__/"
aidlc:
  phase: "test"
  status: "active" # draft | active | passing | failing
  coverage_targets:
    domain_branch_coverage: "100%"
    application_line_coverage: "90%"
  commands:
    run_all: "<e.g., pnpm --filter <module> test>"
    run_unit: "<e.g., pnpm --filter <module> test:unit>"
    run_contract: "<e.g., pnpm --filter <module> test:contract>"
    run_integration: "<e.g., pnpm --filter <module> test:int>"
test_cases:
  - id: "TC-01"
    level: "unit"
    verifies: ["REQ-01", "INV-BIZ-01", "INV-DATA-01"]
    file: "src/<domain-or-module>/__tests__/entity.unit.test.ts"
  - id: "TC-02"
    level: "integration"
    verifies: ["TBL-01", "TBL-02", "INV-DATA-02", "INV-DATA-03"]
    file: "src/<domain-or-module>/__tests__/repository.int.test.ts"
  - id: "TC-03"
    level: "contract"
    verifies: ["EP-01", "AC-01.1", "AC-01.2", "EVT-01"]
    file: "src/<domain-or-module>/__tests__/api.contract.test.ts"
sources:
  - "./product-spec.okf.md"
  - "./solution-design.okf.md"
  - "./interface-contract.okf.md"
  - "./data-schema.okf.md"
  - "./build-plan.okf.md"
tags:
  - test-spec
  - verification
  - quality-gates
  - phase-3
  - test
generated.at: "2026-11-15T00:00:00Z"
---

# <Module / Feature Name> — Agentic Test & Verification Specification

> **VERIFICATION INTEGRITY RULES FOR AGENTS:**
> 1. **Never Weaken a Test to Make It Pass:** If a test fails, fix the implementation code or escalate if the upstream spec (`product-spec.okf.md` / `interface-contract.okf.md`) has a contradiction.
> 2. **No Mocking Inside Integration Tests:** Integration tests (`*.int.test.*`) must run against real ephemeral database/broker containers (e.g., Testcontainers), never mocked SQL repositories.
> 3. **1:1 Traceability:** Every `AC-XX`, `INV-BIZ-XX`, and `INV-DATA-XX` must have at least one automated assertion listed in Section 1.

---

## 1. End-to-End Traceability & Test Matrix

| Test ID | Test Level | Source Spec ID(s) | Scenario / Assertion Summary | Test File Path | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-01` | `Unit` | `REQ-01`, `INV-BIZ-01`, `INV-DATA-01` | Pure domain state machine transitions; rejects negative/float amounts and terminal-state mutations | `__tests__/entity.unit.test.ts` | `passing` |
| `TC-02` | `Integration` | `TBL-01`, `TBL-02`, `INV-DATA-03` | Atomic persistence of entity + outbox event + audit log; concurrent optimistic lock conflict throws `ConcurrencyError` | `__tests__/repository.int.test.ts` | `in-progress` |
| `TC-03` | `Contract` | `EP-01`, `AC-01.1`, `AC-01.2` | `POST /v1/<resource>` returns `201` on valid payload, `200` on idempotent replay, `409` on payload mismatch, `422` on policy violation | `__tests__/api.contract.test.ts` | `pending` |
| `TC-04` | `Contract (Async)` | `EVT-01` | Published CloudEvent payload validates strictly against `events/schemas.json` | `__tests__/events.contract.test.ts` | `pending` |
| `TC-05` | `NFR / Load` | `NFR-01`, `NFR-02` | Sustains `p95 < 150ms` at target RPS; zero duplicate records under 50 concurrent retries | `__tests__/performance.bench.ts` | `pending` |

---

## 2. Detailed Test Case Specifications

### `TC-01`: Domain Invariants & State Transitions (`Unit`)
* **Target File:** `src/<module>/__tests__/entity.unit.test.ts`
* **Required Scenarios:**
  1. `should transition from PENDING to COMPLETED when valid confirmation is applied`
  2. `should throw ImmutableTerminalStateError (INV-BIZ-01) when mutating a COMPLETED or FAILED entity`
  3. `should reject zero, negative, or non-integer amount_minor_units (INV-DATA-01)`

### `TC-02`: Transactional Outbox & Optimistic Locking (`Integration`)
* **Target File:** `src/<module>/__tests__/repository.int.test.ts`
* **Infrastructure Dependencies:** Ephemeral PostgreSQL container with `001_create_tables.sql` applied.
* **Required Scenarios:**
  1. `should atomically insert entity row, audit log row, and unpublished outbox event in a single transaction (INV-DATA-03)`
  2. `should rollback both entity and outbox row if transaction fails mid-flight`
  3. `should reject stale write when two workers update the same entity version concurrently`

### `TC-03`: Synchronous API & Idempotency Contract (`Contract`)
* **Target File:** `src/<module>/__tests__/api.contract.test.ts`
* **Required Scenarios:**
  1. **Happy Path (`AC-01.1`):** Valid `POST` with `Idempotency-Key: K1` returns `201 Created` matching OpenAPI response schema.
  2. **Idempotent Replay:** Repeating identical request with `Idempotency-Key: K1` returns `200 OK` with identical body and creates zero new DB rows.
  3. **Idempotency Conflict:** Repeating `Idempotency-Key: K1` with modified `amount_minor_units` returns `409 IDEMPOTENCY_CONFLICT`.
  4. **Negative Boundary (`AC-01.2`):** Payload violating `INV-BIZ-01` returns `422 BUSINESS_POLICY_VIOLATION`.

---

## 3. Deterministic Test Data & Fixtures

* **Fixture Location:** `src/<module>/__tests__/fixtures/`
* **Synthetic Data Rules:**
  * Never use production PII or real customer emails/IDs in fixtures.
  * Use deterministic seeded UUIDs (`00000000-0000-7000-8000-000000000001`) and frozen clocks (`2026-11-15T00:00:00Z`) so snapshot and contract assertions are 100% reproducible across agent runs.

---

## 4. AI / Agent Evaluation Rubric *(If Module Contains LLM / Agentic Capabilities)*

| Eval ID | Golden Dataset Path | Metric / Assertion | Pass Threshold | Budget / Latency Gate |
| :--- | :--- | :--- | :--- | :--- |
| `EVAL-01` | `__tests__/evals/golden_cases.jsonl` | Schema validity & grounded citation accuracy | `>= 99.0%` | `p95 < 2.5s`, `< 1,500 tokens/call` |
