---
type: interface-contract
title: "<Module / Service Name> — Interface & Event Contracts"
description: "Canonical specification of synchronous APIs (REST/gRPC/GraphQL) and asynchronous domain events, schemas, error taxonomies, and wire-level guarantees."
resource: "src/<domain-or-module>/api/"
aidlc:
  phase: "architecture"
  status: "approved" # draft | review | approved | deprecated
  contract_version: "1.0.0"
  machine_schemas:
    - "src/<domain-or-module>/api/openapi.yaml"
    - "src/<domain-or-module>/events/schemas.json"
endpoints:
  - id: "EP-01"
    method: "POST"
    path: "/v1/<resource>"
    implements_ac:
      - "AC-01.1"
      - "AC-01.2"
events:
  - id: "EVT-01"
    topic: "<domain>.<entity>.<action>.v1"
    direction: "published" # published | consumed
diagrams:
  - type: "contract-sequence"
    inline_anchor: "#4-contract-interaction-sequence"
    board_path: "./diagrams/contract-sequence.excalidraw.md"
sources:
  - "./product-spec.okf.md"
  - "./solution-design.okf.md"
tags:
  - interface-contract
  - api
  - events
  - schema
  - phase-2
generated.at: "2026-11-15T00:00:00Z"
---

# <Module / Service Name> — Interface & Event Contracts

> **Contract-First Rule for Agents:**
> 1. Never introduce breaking changes (removing fields, renaming keys, tightening input types, or changing error codes) without bumping `contract_version` and recording a MADR decision.
> 2. Keep machine-readable schema files (`openapi.yaml`, Protobuf, Zod/TypeBox, JSON Schema) strictly synchronized with this specification.

---

## 1. Synchronous API Contracts

### `EP-01`: `<Action Name>` — `POST /v1/<resource>`

* **Traces To:** `REQ-01` (`AC-01.1`, `AC-01.2`)
* **AuthZ / Scopes Required:** `Bearer JWT` with scope `<domain>:<action>:write`
* **Idempotency:** Required via `Idempotency-Key: <uuid-v4>` header (24h retention window)
* **Rate Limit & SLA:** `100 req/sec per tenant` | `p95 < 150ms` (`NFR-01`)

#### 1.1 Request Schema
```json
{
  "tenant_id": "string (uuid, required)",
  "actor_id": "string (uuid, required)",
  "amount_minor_units": "integer (int64, min: 1, required)",
  "currency": "string (ISO-4217, 3 chars, required)",
  "metadata": {
    "client_reference": "string (max: 64 chars, optional)"
  }
}
```

#### 1.2 Response Schema (`201 Created` / `200 OK`)
```json
{
  "id": "string (uuid)",
  "status": "PENDING | COMPLETED",
  "created_at": "string (ISO-8601 UTC)",
  "trace_id": "string"
}
```

#### 1.3 Deterministic Error Taxonomy
| HTTP Status | Error Code (`error.code`) | Trigger Condition (`AC-XX`) | Retryable by Client? | Remediation / Message |
| :--- | :--- | :--- | :--- | :--- |
| `400` | `INVALID_PAYLOAD` | Schema or boundary validation fails | `false` | Fix field listed in `error.details[]` |
| `403` | `INSUFFICIENT_SCOPE` | Caller lacks required permission or tenant match | `false` | Request elevated role |
| `409` | `IDEMPOTENCY_CONFLICT` | Same `Idempotency-Key` reused with different body | `false` | Generate a new idempotency key |
| `422` | `BUSINESS_POLICY_VIOLATION` | Violates `INV-BIZ-01` (`AC-01.2`) | `false` | Inspect `error.policy_id` |
| `503` | `DOWNSTREAM_UNAVAILABLE` | Upstream dependency circuit breaker open | `true` (Exponential backoff) | Retry after `Retry-After` header |

---

## 2. Asynchronous Event Contracts (Published & Consumed)

### `EVT-01`: `<domain>.<entity>.<action>.v1`

* **Direction:** `Published` (Producer: `src/<module>/` → Consumers: `<Downstream Services>`)
* **Broker / Topic:** `<kafka-topic-or-eventbus-name>`
* **Partition / Ordering Key:** `tenant_id` (Guarantees strict in-order processing per tenant)
* **Delivery Guarantee:** `At-least-once` (Consumers MUST be idempotent on `event_id`)

#### 2.1 CloudEvents / Envelope & Payload Schema
```json
{
  "specversion": "1.0",
  "id": "evt_01J...",
  "source": "urn:service:<module>",
  "type": "<domain>.<entity>.<action>.v1",
  "time": "2026-11-15T00:00:00Z",
  "datacontenttype": "application/json",
  "data": {
    "entity_id": "string (uuid)",
    "tenant_id": "string (uuid)",
    "previous_status": "PENDING",
    "current_status": "COMPLETED",
    "occurred_at": "string (ISO-8601 UTC)"
  }
}
```

---

## 3. Internal Module Port Interfaces (Code-Level Contracts)

| Port Interface | File Location | Methods | Contract Invariant |
| :--- | :--- | :--- | :--- |
| `I<Domain>Repository` | `src/<module>/application/ports.ts` | `save()`, `findById()` | Must execute within active Unit of Work / DB transaction |
| `I<External>Gateway` | `src/<module>/application/ports.ts` | `dispatch()` | Must enforce `3000ms` timeout and map external errors to domain types |

---

## 4. Contract Interaction Sequence

*Paired Visual Board:* [`./diagrams/contract-sequence.excalidraw.md`](./diagrams/contract-sequence.excalidraw.md)

```mermaid
sequenceDiagram
    autonumber
    participant Caller as API Client
    participant API as POST /v1/<resource> (EP-01)
    participant Cache as Idempotency Store
    participant DB as Database + Outbox
    participant Bus as Event Broker (EVT-01)

    Caller->>API: POST /v1/<resource> (Idempotency-Key: K1)
    API->>Cache: Check Key K1
    alt Key K1 Already Processed
        Cache-->>API: Cached Response
        API-->>Caller: 200 OK (Idempotent Replay)
    else New Request
        API->>DB: BEGIN TX -> Insert Entity + Insert Outbox Event
        DB-->>API: COMMIT OK
        API->>Cache: Store Response for K1 (TTL 24h)
        API-->>Caller: 201 Created
        DB--)Bus: Async Outbox Relay publishes EVT-01
    end
```
