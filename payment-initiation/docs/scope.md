# Payment Initiation Module — Scope

| Item | Value |
|---|---|
| Story | GP-PI-001: Define use case scope and boundaries ([#10](https://github.com/AnkitaDJaiswal/GlobalPay/issues/10)) |
| Use case | Customer Credit Transfer Initiation (`pain.001` → `pain.002`) |
| Module | `payment-initiation/` (standalone, separate from the existing GlobalPay app) |
| Status | Draft for review |

## 1. Purpose

The Payment Initiation module lets a corporate client submit a cross-border customer credit transfer instruction to GlobalPay as an ISO 20022 `pain.001` message. GlobalPay receives the instruction, validates it, decides whether to accept or reject it, and reports the outcome back as an ISO 20022 `pain.002` Customer Payment Status Report.

This module is a learning-oriented simulator. It demonstrates how a bank's payment initiation channel handles ISO 20022 messages using Java, Spring Boot, Redis, a message queue and REST APIs.

## 2. Business Context

In the ISO 20022 payments chain, the **initiation** step is the customer-to-bank leg:

```mermaid
flowchart LR
    C[Corporate client<br/>Debtor] -- "pain.001<br/>Credit Transfer Initiation" --> G[GlobalPay<br/>Debtor Agent]
    G -- "pain.002<br/>Payment Status Report" --> C
    G -. "pacs.008 (future use case)" .-> N[Interbank network]
```

This module covers only the customer-to-bank leg. Forwarding accepted payments to the interbank network (`pacs.008`) is a separate, later use case.

## 3. Actors

| Actor | Role in this use case |
|---|---|
| **Corporate client (Debtor)** | Sends payment instructions through the API and reads status reports. |
| **GlobalPay (Debtor Agent)** | Receives, validates, accepts or rejects the instruction and produces the status report. |
| **Operations user** | Looks up payments and their status history for support and troubleshooting. Read-only in this use case. |
| **Creditor / Creditor Agent** | Named in the instruction as the beneficiary and their bank. Not an active participant in this use case. |

## 4. In Scope

1. **Payment submission API** that accepts an ISO 20022 `pain.001` XML message, plus a simplified JSON request that maps to the same internal model.
2. **Schema validation** of the inbound `pain.001` against the official ISO 20022 XSD.
3. **Format and business validation** of the instruction (for example IBAN, BIC, currency, amount and execution date checks). The detailed rules are defined in GP-PI-005.
4. **Idempotent submission**: a retried request with the same idempotency key does not create a second payment.
5. **Duplicate detection** on message and transaction identifiers (`MsgId`, `EndToEndId`).
6. **Asynchronous processing**: the API accepts the request quickly, and validation and the accept/reject decision happen through a message queue.
7. **Payment status lifecycle**: received → accepted or rejected, with every status change recorded. The exact statuses and transitions are defined in GP-PI-004.
8. **`pain.002` generation**: a schema-valid status report with ISO 20022 status and reason codes for every outcome.
9. **Query APIs** to look up a payment, its status history and its `pain.002` report.
10. **Persistence and audit trail**: payments, status history, and the raw inbound and outbound XML messages.
11. **Observability**: correlation IDs in logs, health checks and basic metrics.
12. **Automated tests**: unit, integration (with real PostgreSQL, Redis and the message broker in containers) and end-to-end scenarios.

## 5. Out of Scope

| Item | Reason / where it belongs |
|---|---|
| Interbank processing and `pacs.008` / `pacs.002` | Future use case: interbank transfer and tracking. |
| Cancellation, recall and returns (`camt.056`, `camt.029`, `pacs.004`) | Future use case: exceptions and investigations. |
| Account statements and notifications (`camt.052/053/054`) | Future use case: account reporting. |
| Sanctions and AML screening | Future use case: compliance gate. |
| Account balance checks, fund reservation and booking | No core banking ledger in this use case. |
| FX conversion and pricing | Not needed for the initiation leg. |
| Real SWIFT, SWIFTNet or banking network connectivity | Simulator only; no real funds move. |
| File-based channels (SFTP, host-to-host) | REST API is the only channel. |
| User interface | Backend-first; APIs only. |
| Authentication and authorization (OAuth2, mTLS) | Deferred; may be added as a later hardening story. |
| Direct debits (`pain.008`) and payment cancellation by the customer (`camt.055`) | Not part of credit transfer initiation. |

## 6. Assumptions

1. Each submitted `pain.001` carries **one payment information block with one credit transfer transaction** for the MVP. Batch support (many transactions per message) is a possible extension and is confirmed or deferred in GP-PI-003.
2. All clients are trusted for now; client identity comes from a request header and is not authenticated.
3. GlobalPay acts as the **debtor agent** for every payment it receives.
4. The debtor account is assumed to exist and be in good standing; there is no account lookup.
5. Message versions, supported currencies and amount limits are decided in GP-PI-002 and GP-PI-003, not here.
6. The module runs locally with Docker Compose (PostgreSQL, Redis, message broker).

## 7. Constraints

- **Separation:** all code, configuration and documentation for this use case live in `payment-initiation/`. The existing GlobalPay application at the repository root is not changed.
- **Technology:** Java 21, Spring Boot, Maven, PostgreSQL, Redis, and a message queue (RabbitMQ is the current preference; confirmed in the HLD, GP-PI-008).
- **Standards:** ISO 20022 messages must validate against the official XSDs. Usage follows CBPR+ guidelines where practical, including structured or hybrid postal addresses.
- **Simulation:** no real funds move and no external network is contacted.

## 8. Success Criteria

The use case is complete when:

1. A valid `pain.001` submitted through the API ends in an accepted status with a schema-valid `pain.002`.
2. An invalid `pain.001` ends in a rejected status with a `pain.002` that carries the correct reason code(s).
3. Resubmitting the same request with the same idempotency key returns the original result without creating a new payment.
4. A duplicate `MsgId` or `EndToEndId` is detected and rejected.
5. Every status change is visible in the payment's history.
6. The automated test suite covers the happy path, each rejection type, idempotent replay and duplicates.
7. A new developer can run the module locally and submit a payment by following the README.

## 9. Open Questions

These are resolved by the next Phase A stories:

| Question | Resolved in |
|---|---|
| Which `pain.001` and `pain.002` versions? | GP-PI-002 |
| Which currencies, amount limits and charge bearer options? Single or batch transactions? | GP-PI-003 |
| Which statuses, transitions and reason codes? | GP-PI-004 |
| Which validation rules, at which layer? | GP-PI-005 |

## 10. Related Stories

- **Phase A (requirements):** GP-PI-001 to GP-PI-005
- **Phase B (design):** GP-PI-006 to GP-PI-011
- **Phase C (database):** GP-PI-012 to GP-PI-014
- **Phase D–F (build, test, run):** GP-PI-015 to GP-PI-045
