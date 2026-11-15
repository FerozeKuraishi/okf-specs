---
type: tech-debt
title: "<Module / Domain Name> — Technical Debt Registry"
description: "Co-located ledger of intentional architectural/technical trade-offs, legacy shortcuts, ongoing interest costs, remediation triggers, and strict containment rules for coding agents."
resource: "src/<domain-or-module>/"
aidlc:
  phase: "architecture"
  owner: "<Tech Lead / Architect>"
debt_items:
  - id: "TD-01"
    title: "<Short Debt Summary>"
    status: "active" # active | remediating | resolved | accepted-permanent
    quadrant: "deliberate-prudent" # deliberate-prudent | deliberate-reckless | inadvertent-prudent | bit-rot
    severity: "medium" # critical | high | medium | low
    origin_decision: "./decisions/adr-001-<slug>.okf.md"
    affected_files:
      - "src/<domain-or-module>/<file>.ts"
    remediation_trigger: "<Quantifiable condition that forces paydown, e.g., When daily volume exceeds 50k rows or before multi-region launch>"
sources:
  - "./solution-design.okf.md"
  - "./decisions/adr-001-<slug>.okf.md"
tags:
  - tech-debt
  - guardrails
  - remediation
  - phase-2
generated.at: "2026-11-15T00:00:00Z"
---

# <Module / Domain Name> — Technical Debt Registry

> **CRITICAL CONTAINMENT RULE FOR AGENTS:**
> Any pattern documented in this file as `active` technical debt is a **contained compromise**, NOT a reference implementation.
> 1. **Do NOT copy or propagate** debt patterns (`TD-XX`) into new files, handlers, or modules.
> 2. If your task in `build-plan.okf.md` touches an `affected_files` path and triggers a `remediation_trigger`, flag it for paydown before adding new complexity on top.

---

## 1. Active Tech Debt Summary Matrix

| Debt ID | Title | Quadrant | Severity | Affected Code Path(s) | Origin MADR | Remediation Trigger | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TD-01` | <Short title of compromise> | `deliberate-prudent` | `medium` | `src/<module>/<file>` | `ADR-001` | <e.g., >100 req/sec or Phase 2 rollout> | `active` |

---

## 2. Detailed Tech Debt Records

### `TD-01`: <Short Debt Summary>

* **Status:** `active` | `remediating` | `resolved`
* **Fowler Quadrant:** `Deliberate & Prudent` *(We know what the ideal design is, and took a conscious shortcut to meet a specific delivery milestone)*
* **Origin Decision:** [`./decisions/adr-001-<slug>.okf.md`](./decisions/adr-001-<slug>.okf.md)
* **Affected Code (`resource`):** `src/<domain-or-module>/<file>#L1-L100`

#### 2.1 Context & Why the Debt Was Taken
<Explain what was built as a compromise and why it was the right trade-off at the time (e.g., shipping MVP for `KPI-01` without waiting for the enterprise event bus migration).>

#### 2.2 Principal vs. Interest (Cost Breakdown)
* **The Principal (Cost to Fix Today):** <e.g., ~2 engineering days / 1 agent build-plan cycle to extract port and wire Kafka consumer.>
* **The Interest (Ongoing Cost of Leaving It Unfixed):**
  * **Operational / Performance Cost:** <e.g., Synchronous DB polling adds 15% CPU load during peak hours.>
  * **Developer / Agent Friction:** <e.g., Requires manual mock setup in integration tests.>
  * **Blast Radius / Risk:** <e.g., Single-node cron lock fails over slowly if pod restarts.>

#### 2.3 Agent Containment Guardrails
* **DO NOT:** <e.g., Do not add new polling jobs to `legacyPoller.ts`.>
* **INSTEAD:** <e.g., Implement all new domain logic behind `IDomainEventPublisher` so swapping the adapter requires zero domain changes.>

#### 2.4 Remediation Trigger & Paydown Plan
* **Hard Trigger Condition:** <Concrete metric, date, or feature dependency that automatically promotes this item into `build-plan.okf.md`.>
* **Target Remediation Steps:**
  1. <Step 1: Implement target adapter conforming to `interface-contract.okf.md`.>
  2. <Step 2: Run dual-write / shadow verification defined in `test-spec.okf.md`.>
  3. <Step 3: Remove legacy code path and update status of `TD-01` to `resolved`.>

---

## 3. Resolved / Paid-Down Debt Log

| Debt ID | Title | Resolved Date | Resolution Commit / PR | Verification Link |
| :--- | :--- | :--- | :--- | :--- |
| `TD-00` | <Example resolved debt> | `2026-11-15` | `<git-sha>` | `test-spec.okf.md#TC-05` |
