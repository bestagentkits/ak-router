# P0: Architecture and feasibility

Status: planned, not accepted.

**Dependencies:** None

**Deliverable:** A dated decision record selecting a gateway strategy, validated contracts and threat model.

## Work items

- [ ] **AR-001** Audit CLIProxyAPI, 9Router, OmniRoute, Bifrost, LiteLLM and existing ecosystem gateways; compare licenses, public extension APIs, maintenance and security.
- [ ] **AR-002** Prototype transparent interception, protocol conversion, streaming and tool calls using synthetic fixtures and permitted APIs; compare embedding vs sidecar vs minimal implementation.
- [ ] **AR-003** Build the runtime/provider/auth matrix from installed versions and authoritative provider terms; record local, self-hosted and hosted/background restrictions.
- [ ] **AR-004** Threat model, data-flow diagrams, isolation, egress, secret boundaries and abuse cases.
- [ ] **AR-005** Versioned API, model registry, account/quota, session, policy and event contracts; identify shared package boundaries.
- [ ] **AR-006** Freeze eval workloads and benchmark baselines: direct, sticky, rules-only, adaptive; capture price provenance and sample sizes.
- [ ] **AR-007** ADR for engine choice, storage, packaging, licenses, integration strategy and operational cost; record stop/continue decision.

## Exit gate

- [ ] Proof of concept with Claude Code, Codex and Pi (or documented supported substitute); official API/BYOK path, no unsupported OAuth.
- [ ] Protocol fixtures preserve streaming, tools, usage and errors; demonstrate fail-closed egress hook and cache telemetry.
- [ ] Owner reviews ADR, compatibility evidence, test logs and estimated maintenance. Stop if existing product meets goals with a thinner integration.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
