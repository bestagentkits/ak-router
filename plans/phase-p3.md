# P3: Privacy Shield and Secret Broker

Status: planned, not accepted.

**Dependencies:** P1; local-only development can overlap P2; hosted use requires relevant P2 gates

**Deliverable:** Task-preserving masking and capability-bound secret use without revealing values to agents.

## Work items

- [ ] **AR-301** Schema-aware parsing of all supported messages, tool definitions/results, attachments and headers.
- [ ] **AR-302** Local exact-match, format, entropy and PII detectors; custom policy and false-positive controls.
- [ ] **AR-303** Typed placeholders, stable scoped pseudonyms, permitted partial masks and opaque references; no secret suffix by default for low-entropy values.
- [ ] **AR-304** Encrypted session-scoped mapping, retention/rotation/revocation, collision handling; never authorize by ref alone.
- [ ] **AR-305** Operation-scoped broker with approved connector, destination, principal, grant, budget, TTL and sanitized response.
- [ ] **AR-306** Secure input and explicit approvals through trusted UI; never ask user to paste keys in chat.
- [ ] **AR-307** Response, streaming, tool-output and log filtering; prevent reconstruction and encoded/split leakage where supported.
- [ ] **AR-308** Final egress scan after translation; block unknown fields/attachments under strict policy; prevent alternate outbound paths where runtime isolation permits.
- [ ] **AR-309** Privacy utility and adversarial tests covering injection, cross-tenant references and exfiltration.

## Exit gate

- [ ] Zero planted secret leakage on mandatory corpus including classifier, logs, errors and output; report limits, not absolute guarantees.
- [ ] Task fixtures complete through broker without agent-visible raw credentials; unauthorized destination, operation, tenant, expired grant and reference replay rejected.
- [ ] No blanket arbitrary shell secret injection guarantee; unsupported data modes fail closed or stay local.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
