---
type: data-schema
title: "<Module / Domain Name> — Database & Data Model Specification"
description: "Co-located database schema, entity-relationship model, table definitions, indexing strategy, data invariants, and PII/compliance classification."
resource: "postgresql://<cluster>/<database>/<schema>"
aidlc:
  phase: "architecture"
  status: "approved" # draft | review | approved | deprecated
  orm_or_migration_path: "src/<domain-or-module>/infrastructure/db/migrations/"
tables:
  - id: "TBL-01"
    name: "<domain_entities>"
    classification: "confidential" # public | internal | confidential | restricted-pii
    retention_period: "7 years"
  - id: "TBL-02"
    name: "<domain_outbox_events>"
    classification: "internal"
    retention_period: "14 days (partition drop)"
diagrams:
  - type: "er-diagram"
    inline_anchor: "#1-entity-relationship-model-er-diagram"
    board_path: "./diagrams/er-schema.excalidraw.md"
sources:
  - "./product-spec.okf.md"
  - "./solution-design.okf.md"
tags:
  - data-schema
  - table
  - database
  - er-diagram
  - phase-2
generated.at: "2026-11-15T00:00:00Z"
---

# <Module / Domain Name> — Database & Data Model Specification

> **Data Governance Rules for Agents:**
> 1. **Zero Unindexed Foreign Keys or Tenant Queries:** Every query in `src/<module>/` MUST filter by `tenant_id` and hit a documented composite index.
> 2. **Backward-Compatible Migrations Only (Expand & Contract):** Never drop or rename a column in the same release that removes code references.
> 3. **PII Redaction:** Columns marked `PII: true` below MUST NEVER be serialized into logs, error messages, or unencrypted analytics streams.

---

## 1. Entity-Relationship Model (ER Diagram)

*Paired Visual Board:* [`./diagrams/er-schema.excalidraw.md`](./diagrams/er-schema.excalidraw.md)

```mermaid
erDiagram
    DOMAIN_ENTITY ||--o{ DOMAIN_AUDIT_LOG : "records history"
    DOMAIN_ENTITY ||--o{ DOMAIN_OUTBOX_EVENT : "emits transactionally"

    DOMAIN_ENTITY {
        uuid id PK
        uuid tenant_id "Indexed, Non-Null"
        string status "PENDING | COMPLETED | FAILED"
        bigint amount_minor_units "CHECK > 0"
        char_3 currency "ISO-4217"
        int version "Optimistic Lock"
        timestamptz created_at
        timestamptz updated_at
    }

    DOMAIN_AUDIT_LOG {
        uuid id PK
        uuid entity_id FK
        uuid tenant_id
        uuid actor_id "PII: Pseudonymous"
        string from_status
        string to_status
        jsonb metadata
        timestamptz occurred_at
    }

    DOMAIN_OUTBOX_EVENT {
        uuid id PK
        uuid aggregate_id FK
        string event_type
        jsonb payload
        timestamptz published_at "Nullable until relayed"
        timestamptz created_at
    }
```

---

## 2. Table Specifications & Column Dictionary

### `TBL-01`: `<domain_entities>`
* **Primary Purpose:** Source of truth for `<domain concept>` lifecycle state (`REQ-01`).
* **Write Pattern:** High-concurrency OLTP inserts and optimistic-locked status updates.
* **Read Pattern:** Point lookups by `(tenant_id, id)` and paginated list queries by `(tenant_id, created_at DESC)`.

| Column Name | Data Type | Nullable | Default | Constraints / Invariants | PII / Sensitivity | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PRIMARY KEY` | `None` | Globally unique aggregate identifier (UUIDv7 preferred) |
| `tenant_id` | `UUID` | `NOT NULL` | — | `RLS Policy Key` | `Internal` | Owning tenant/organization ID |
| `status` | `VARCHAR(32)` | `NOT NULL` | `'PENDING'` | `CHECK (status IN (...))` | `None` | Current state machine state |
| `amount_minor_units` | `BIGINT` | `NOT NULL` | — | `CHECK (amount_minor_units > 0)` | `Confidential` | Monetary value in minor units (cents) |
| `version` | `INTEGER` | `NOT NULL` | `1` | Incremented on every write | `None` | Optimistic concurrency version |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `NOW()` | Immutable | `None` | Creation timestamp (UTC) |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `NOW()` | Updated on mutation | `None` | Last modification timestamp (UTC) |

---

## 3. Indexing, Partitioning & Access Patterns

| Index Name | Table | Columns | Type | Target Query / Access Pattern |
| :--- | :--- | :--- | :--- | :--- |
| `pk_domain_entities` | `<domain_entities>` | `(id)` | `B-Tree UNIQUE` | Primary key lookup |
| `idx_entities_tenant_created` | `<domain_entities>` | `(tenant_id, created_at DESC)` | `B-Tree` | Tenant dashboard pagination (`NFR-01`) |
| `idx_outbox_unpublished` | `<domain_outbox_events>` | `(created_at ASC) WHERE published_at IS NULL` | `Partial B-Tree` | Outbox relay worker polling |

---

## 4. Data Integrity & State Machine Invariants

* **`INV-DATA-01` (Monetary Precision):** Never store monetary amounts as `FLOAT` or `DOUBLE`; always use `BIGINT` minor units or exact `NUMERIC(19,4)`.
* **`INV-DATA-02` (State Transitions):** Valid transitions for `status` are strictly:
  * `PENDING -> COMPLETED`
  * `PENDING -> FAILED`
  * Terminal states (`COMPLETED`, `FAILED`) are immutable (`INV-BIZ-01`).
* **`INV-DATA-03` (Transactional Outbox):** Any mutation to `<domain_entities>` MUST insert a corresponding row into `<domain_outbox_events>` and `<domain_audit_log>` within the exact same database transaction.
