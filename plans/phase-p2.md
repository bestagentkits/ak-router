# P2: AK Vault GA readiness

Status: planned, not accepted.

**Dependencies:** P0 accepted; parallel with P1

**Deliverable:** Production-grade, explicitly reviewed secret access; coordinate in AK Vault rather than duplicating it.

## Work items

- [ ] **AV-201** Reconcile existing AK Vault GA epic bestagentkits/ak-vault#8 and current release gates; owner confirms scope.
- [ ] **AV-202** Close outstanding mandatory red-team scenarios with evidence at release commit.
- [ ] **AV-203** Remote MCP/browser isolation, audience binding, replay protection, revocation and disclosure tests.
- [ ] **AV-204** Lease-specific release gates, workload identity, scoped grants, trust pinning, expiry and no-clawback documentation.
- [ ] **AV-205** Rotation, recovery, lost-device and rollback/restore drills.
- [ ] **AV-206** Scan logs, traces, errors, crash reports and exports for planted secrets; minimize plaintext transit.
- [ ] **AV-207** Capacity/soak tests, runbooks, alerts and kill switch.
- [ ] **AV-208** Independent security review recommended; explicit security/product approval and evidence before GA.

## Exit gate

- [ ] All applicable release gates pass on exact released commit; no unresolved Critical/High findings in GA scope.
- [ ] Cloud Vault is not required for local Router; hosted production secret handling remains gated until P2 acceptance.
- [ ] No claim that zero-knowledge storage implies end-to-end protection for every transit path.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
