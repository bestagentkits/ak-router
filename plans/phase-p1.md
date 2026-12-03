# P1: Gateway foundation and native auth

Status: planned, not accepted.

**Dependencies:** P0 accepted

**Deliverable:** A local-first gateway with explicit support tiers, safe credentials and bounded inference.

## Work items

- [ ] **AR-101** Daemon lifecycle, loopback default, health, version negotiation, SQLite migrations and configuration.
- [ ] **AR-102** OpenAI Chat Completions/Responses and Anthropic Messages adapters; Gemini-native and other protocols as independently verified.
- [ ] **AR-103** Provider registry/model catalog/capabilities, versioned pricing and cache metadata.
- [ ] **AR-104** Multi-account and provider credential refs; separate identity, entitlement, quota pool and credential.
- [ ] **AR-105** Provider-authorized quota scheduling, budget reservation, retry classification, jitter, circuit breakers and backpressure.
- [ ] **AR-106** Session affinity, checkpoint/recovery contract, no blind mid-stream replay; distinguish unknown completion.
- [ ] **AR-107** Scoped router API keys, OAuth/device flow where supported, workload identity, revocation and refresh.
- [ ] **AR-108** Runtime adapter discovery, safe config diff/apply/rollback and native login handoff; no interception of unauthorized subscription tokens.
- [ ] **AR-109** Local Vault/OS-keychain backend; secret refs only in config.
- [ ] **AR-110** Bounded telemetry, audit, request IDs, cancellation, safe error taxonomy and usage provenance.

## Exit gate

- [ ] Mock protocol/concurrency/fault tests and permitted live-provider smoke tests pass.
- [ ] Revoked credentials, shared quota exhaustion and budget denials fail closed; no cross-account substitution outside grant.
- [ ] Local operation and rollback tested; privacy-sensitive workloads remain disabled until P3.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
