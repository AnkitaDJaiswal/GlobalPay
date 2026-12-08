# Payment Initiation Module — Decision Log

Decisions for the `payment-initiation/` module. Each record is added by the story that makes the decision and is not edited afterwards; a later decision that changes it is added as a new record that supersedes it.

| ID | Decision | Story | Status |
|---|---|---|---|
| DR-PI-001 | ISO 20022 message versions: `pain.001.001.09` in, `pain.002.001.10` out | GP-PI-002 | Proposed |

---

## DR-PI-001: ISO 20022 Message Versions

- **Story:** GP-PI-002 ([#11](https://github.com/AnkitaDJaiswal/GlobalPay/issues/11))
- **Date:** 2026-12-08
- **Status:** Proposed (becomes Accepted when GP-PI-002 is merged)

### Context
The module receives customer credit transfer instructions and returns status reports. ISO 20022 publishes several versions of `pain.001` and `pain.002`, each with its own XSD and namespace. One version of each must be chosen before the data set, validation rules and code generation can be defined.

### Decision
- Inbound: **`pain.001.001.09`** (Customer Credit Transfer Initiation)
- Outbound: **`pain.002.001.10`** (Customer Payment Status Report)
- Validate against the base ISO 20022 XSDs from the ISO 20022 message catalogue; apply selected CBPR+ usage rules as business validation.
- Support exactly one version of each message.

### Reasons
- Both are the versions used by SWIFT CBPR+ for the customer-to-bank leg.
- They come from the same 2019 release, so their shared data types match.
- They include `UETR`, `BICFI`, LEI and a richer structured postal address, all needed for modern cross-border flows.
- They pair with `pacs.008.001.08` / `pacs.002.001.10` for a future interbank use case.

### Alternatives rejected
- `pain.001.001.03` / `pain.002.001.03`: legacy, missing `UETR` and LEI.
- `pain.001.001.11+` / `pain.002.001.12+`: newer, but not the CBPR+ baseline for this leg; less reference material.

### Consequences
- Messages declaring any other version or namespace are rejected with `FF01`.
- Full CBPR+ conformance is not claimed; the module documents which CBPR+ rules it applies.
- Moving to a newer version later means new XSDs, regenerated classes and updated mappers; the internal domain model is kept independent of the XML classes to limit that impact.

Details: [message-versions.md](message-versions.md)
