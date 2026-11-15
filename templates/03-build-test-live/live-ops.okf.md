---
type: live-ops
title: "<Module / Service Name> — Live Operations, Telemetry & Value Realization"
description: "Co-located production specification covering SLIs/SLOs, OpenTelemetry instrumentation, feature flags, incident runbooks, and continuous value verification against Product KPIs."
resource: "src/<domain-or-module>/"
aidlc:
  phase: "live"
  deployment_status: "production" # staging | canary | production | deprecated
  oncall_owner: "<Team / PagerDuty Schedule>"
  feature_flags:
    - flag_key: "ff_<domain>_<feature>_enabled"
      default_state: "false"
      rollout_strategy: "1% -> 10% -> 50% -> 100%"
slos:
  - id: "SLO-01"
    sli: "Availability (non-5xx responses on EP-01)"
    target: "99.95%"
    window: "28d rolling"
  - id: "SLO-02"
    sli: "Latency (EP-01 p95 duration)"
    target: "< 150ms"
    window: "28d rolling"
value_realization:
  - kpi_id: "KPI-01"
    product_spec_ref: "./product-spec.okf.md#13-measurable-value-outcomes-kpis--okrs"
    telemetry_metric: "<domain>_<action>_completed_total / <domain>_<action>_initiated_total"
    target: ">= 75%"
sources:
  - "./product-spec.okf.md"
  - "./solution-design.okf.md"
  - "./interface-contract.okf.md"
  - "./tech-debt.okf.md"
  - "./test-spec.okf.md"
tags:
  - live-ops
  - observability
  - runbook
  - slo
  - value-realization
  - phase-3
  - live
generated.at: "2026-11-15T00:00:00Z"
---

# <Module / Service Name> — Live Operations, Telemetry & Value Realization

> **CLOSED-LOOP AIDLC RULE:**
> This file connects **Live Production Behavior** back to **Phase 1 Product Value (`product-spec.okf.md`)** and **Phase 2 Architecture & Tech Debt (`tech-debt.okf.md`)**. Coding agents adding features in `src/<module>/` MUST instrument the metrics, logs, and traces specified below.

---

## 1. Value Realization Telemetry (Closing the Loop to `product-spec.okf.md`)

| KPI ID | Business Value Metric (`product-spec.okf.md`) | PromQL / Telemetry Query | Baseline | Target | Current Live Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `KPI-01` | <e.g., End-to-end completion rate> | `sum(rate(<domain>_completed_total[24h])) / sum(rate(<domain>_initiated_total[24h]))` | `62%` | `>= 75%` | `Pending Launch` |
| `KPI-02` | <e.g., Reconciliation error rate> | `sum(rate(<domain>_reconciliation_error_total[24h]))` | `4.2%` | `< 0.1%` | `Pending Launch` |

---

## 2. Technical SLIs, SLOs & Error Budgets

| SLO ID | Indicator (SLI) | Traces To NFR | Objective (SLO) | Burn-Rate Alert Threshold | Dashboard / Alert Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SLO-01` | Successful requests (`status != 5xx`) | `NFR-02` | `99.95%` (28d) | `> 14.4x` burn over 1h (`P1 Page`) | `grafana://<dashboard-uid>` |
| `SLO-02` | Request latency (`p95`, `p99`) | `NFR-01` | `p95 < 150ms`, `p99 < 300ms` | `p95 > 180ms` for 15m (`P2 Warn`) | `grafana://<dashboard-uid>` |
| `SLO-03` | Outbox relay lag (`unpublished_age_seconds`) | `NFR-02` | `< 5 seconds` | `> 30 seconds` for 5m (`P2 Warn`) | `grafana://<dashboard-uid>` |

---

## 3. Required Instrumentation Contract (Metrics, Logs & Traces)

### 3.1 OpenTelemetry Metrics
| Metric Name | Type | Labels / Attributes (Low Cardinality Only!) | Emitted Where |
| :--- | :--- | :--- | :--- |
| `<domain>_requests_total` | `Counter` | `endpoint`, `status_code`, `error_code` | `src/<module>/api/controller.ts` |
| `<domain>_operation_duration_ms` | `Histogram` | `operation`, `outcome` | `src/<module>/application/commandHandler.ts` |
| `<domain>_outbox_pending_count` | `Gauge` | `event_type` | `src/<module>/infrastructure/db/outboxRelay.ts` |

### 3.2 Structured Logging Rules
* **Required Correlation Keys on Every Log Line:** `trace_id`, `span_id`, `tenant_id`, `entity_id`, `work_unit_version`.
* **Forbidden in Logs (`data-schema.okf.md` PII Rule):** Raw request bodies, auth tokens, or any column marked `PII` / `Confidential`.

---

## 4. Release, Feature Flags & Rollback Protocol

* **Feature Flag:** `ff_<domain>_<feature>_enabled`
* **Progressive Rollout Gates:**
  1. **Stage 1 (`Internal / Shadow`):** Enable for internal test tenants; verify zero `SLO-01` / `SLO-02` regressions for 24h.
  2. **Stage 2 (`10% Canary`):** Enable for 10% of production traffic; verify `KPI-01` telemetry emits accurately.
  3. **Stage 3 (`100% GA`):** Full rollout; schedule cleanup of legacy code path in `tech-debt.okf.md`.
* **Instant Kill-Switch / Rollback (<60 seconds):**
  * Set `ff_<domain>_<feature>_enabled = false` in feature flag control plane.
  * Database schema changes in `data-schema.okf.md` are expand-only and safe to leave in place during code rollback.

---

## 5. Incident Triage Runbooks (Human & Autonomous SRE Agents)

### `RUNBOOK-01`: High Outbox Relay Lag (`SLO-03` Breach)
1. **Symptom:** Alert `OutboxRelayLagHigh` fires (`unpublished_age_seconds > 30s`).
2. **Diagnostic Checks:**
   * Check database lock contention on `<domain_outbox_events>` (`TBL-02`).
   * Check downstream event broker (`EVT-01`) health and consumer throttling.
3. **Mitigation Steps:**
   * Scale async worker replicas from `N` to `2N`.
   * If caused by `TD-01` (polling bottleneck documented in `tech-debt.okf.md#TD-01`), mark `TD-01` `remediation_trigger` as **TRIGGERED** and promote paydown work unit into `build-plan.okf.md`.

---

## 6. Production Feedback & Drift Log

| Date | Observation / Incident / Drift | Impacted Spec | Action Taken |
| :--- | :--- | :--- | :--- |
| `2026-11-15` | <e.g., Observed peak volume hit 45k rows/day, approaching `TD-01` trigger of 50k.> | `tech-debt.okf.md#TD-01` | Scheduled `WU-05` in next sprint's `build-plan.okf.md`. |
