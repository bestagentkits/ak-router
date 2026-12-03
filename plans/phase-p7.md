# P7: Ecosystem integration

Status: planned, not accepted.

**Dependencies:** P3/P4/P5; P2 for hosted secrets; P6 for active adaptive rollout

**Deliverable:** Incremental integration without forcing replacement of existing gateways.

## Work items

- [ ] **AR-701** AgentKit Desktop, CLI, Skills, runtime configuration and analytics parity.
- [ ] **AR-702** AK Vault scoped broker, leases and audit integration.
- [ ] **AR-703** CloudHarness model profiles, spend guards, egress and task traces.
- [ ] **AR-704** TOSE Cloud Agents provisioning, workload identity, secret leases and compute/inference accounting.
- [ ] **AR-705** Dewee provider integration, tenant/workspace policy and usage reconciliation; retain billing/credits/control plane.
- [ ] **AR-706** AgentKit docs: onboarding, migration, capability matrix and security boundaries.

## Exit gate

- [ ] At least one permitted end-to-end workflow per integration, including cancellation, revocation, isolation, accounting and failure recovery.
- [ ] No weakening of product security controls or provider entitlement; keep existing gateway as rollback.
- [ ] Each repository owns its product-specific control plane; shared contract version negotiation tested.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
