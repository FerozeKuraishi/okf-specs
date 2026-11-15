---
type: decision
title: "ADR-<NNN>: <Short Action-Oriented Decision Title>"
description: "MADR (Markdown Any Decision Record) capturing a Business, Architecture, or Technical decision alongside machine-enforceable constraints for coding agents."
resource: "src/<domain-or-module>/"
decision:
  id: "ADR-<NNN>"
  domain: "architecture" # business | architecture | technical
  status: "accepted" # proposed | accepted | rejected | deprecated | superseded
  date: "2026-11-15"
  deciders:
    - "<Name / Role — e.g., Product Owner, Lead Architect, Tech Lead>"
  consulted:
    - "<Stakeholder / Security / DBA>"
  informed:
    - "<Engineering Team & Coding Agents>"
  supersedes: [] # e.g., ["./adr-001-old-choice.okf.md"]
  superseded_by: null # e.g., "./adr-005-new-choice.okf.md"
  creates_tech_debt: "./tech-debt.okf.md#TD-01" # null if no debt introduced
enforces_constraints:
  - id: "CONST-ADR-<NNN>-01"
    scope: "src/<domain-or-module>/**"
    rule: "<Explicit invariant coding agents MUST obey, e.g., All external webhook dispatches must use the Transactional Outbox table; never call external HTTP inside a DB transaction.>"
sources:
  - "../product-spec.okf.md"
  - "../solution-design.okf.md"
tags:
  - decision
  - madr
  - adr
  - business-decision
  - architecture-decision
  - technical-decision
  - phase-2
generated.at: "2026-11-15T00:00:00Z"
---

# ADR-<NNN>: <Short Action-Oriented Decision Title>

* **Decision Domain:** `business` | `architecture` | `technical`
* **Status:** `proposed` | `accepted` | `rejected` | `deprecated` | `superseded by ADR-XXX`
* **Date:** `2026-11-15`
* **Deciders:** `<Names / Roles>`
* **Impacted Code Path (`resource`):** `src/<domain-or-module>/`

---

## 1. Context and Problem Statement

<Describe the context and problem statement in 2–4 sentences. What business policy (`business`), system boundary (`architecture`), or implementation/library choice (`technical`) forces us to make a decision right now? Link to `REQ-XX` or `NFR-XX` where applicable.>

---

## 2. Decision Drivers

* **<Driver 1 — Business / Value>:** <e.g., Must support instant self-service cancellation to hit `KPI-01`.>
* **<Driver 2 — Quality Attribute / NFR>:** <e.g., Must guarantee at-least-once delivery under `NFR-02`.>
* **<Driver 3 — Delivery / Operational Constraint>:** <e.g., Must use existing PostgreSQL infrastructure without introducing a new datastore before Q2.>
* **<Driver 4 — Agent Maintainability>:** <e.g., Pattern must be explicit, strongly typed, and testable in isolation by coding agents.>

---

## 3. Considered Options

1. **Option 1:** `<Chosen Option Name>` *(Selected)*
2. **Option 2:** `<Alternative Option A>`
3. **Option 3:** `<Alternative Option B / Do Nothing>`

---

## 4. Decision Outcome

**Chosen Option:** **Option 1 — `<Chosen Option Name>`**, because `<concise justification linking back to the Decision Drivers and explaining why it wins over Options 2 and 3>`.

### 4.1 Consequences

* **Good (Positive Consequences):**
  * `+` <e.g., Guarantees atomic state transitions and zero lost events.>
  * `+` <e.g., Keeps local development and agent test execution simple.>
* **Bad (Negative Consequences / Trade-offs):**
  * `-` <e.g., Adds ~25ms polling latency vs. direct in-memory dispatch.>
* **Neutral / Follow-up:**
  * `~` <e.g., Requires a scheduled cleanup job for processed outbox rows (tracked in `tech-debt.okf.md#TD-01`).>

### 4.2 Confirmation & Agent Guardrails

> **Mandatory Rules for Coding & Review Agents (`enforces_constraints`):**
> - **MUST:** `<What patterns, interfaces, or libraries agents must use in src/<domain-or-module>/>`
> - **MUST NOT:** `<What anti-patterns or bypassed layers agents are forbidden from writing>`
> - **Automated Verification:** `<Linter rule, architecture test, or CI check that validates compliance — linked in test-spec.okf.md>`

---

## 5. Pros and Cons of the Options (MADR Deep Dive)

### 5.1 Option 1: `<Chosen Option Name>`
* **Description:** <Brief technical/business summary of Option 1.>
* **Pros:**
  * `+` Good, because it satisfies `<Driver 1>` and `<Driver 2>`.
  * `+` Good, because `<reason>`.
* **Cons:**
  * `-` Bad, because `<trade-off>`.

### 5.2 Option 2: `<Alternative Option A>`
* **Description:** <Brief technical/business summary of Option 2.>
* **Pros:**
  * `+` Good, because `<reason>`.
* **Cons:**
  * `-` Bad, because it violates `<Driver 3>`.
  * `-` Rejected because `<reason>`.

### 5.3 Option 3: `<Alternative Option B / Status Quo>`
* **Description:** <Brief summary.>
* **Pros:**
  * `+` Zero upfront implementation effort.
* **Cons:**
  * `-` Fails to solve the core problem in `product-spec.okf.md`.

---

## 6. Links & Traceability

* **Upstream Product Spec:** [`../product-spec.okf.md`](../product-spec.okf.md)
* **Solution Design:** [`../solution-design.okf.md`](../solution-design.okf.md)
* **Resulting Tech Debt (if any):** [`../tech-debt.okf.md#TD-01`](../tech-debt.okf.md)
