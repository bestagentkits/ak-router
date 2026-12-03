# P5: Desktop, API, MCP, CLI, SDK and Skills

Status: planned, not accepted.

**Dependencies:** P1; P3/P4 capabilities exposed only when gated

**Deliverable:** Consistent user and agent experience across all surfaces.

## Work items

- [ ] **AR-501** Standalone web dashboard (local by default) with shared UI contracts.
- [ ] **AR-502** AgentKit Desktop module (reuse existing Wails/shared UI); daemon, tray, health, updates.
- [ ] **AR-503** Guided onboarding, runtime detection, dry-run config, reversible projection and repair.
- [ ] **AR-504** Account consent, connection tests, reconnect, revoke; no token reveal.
- [ ] **AR-505** Alias and policy editor, structured preview, simulation and approvals.
- [ ] **AR-506** Usage, quota, cache, trace, privacy and recommendation views with provenance.
- [ ] **AR-507** ak router command group, JSON output, stable error codes, noninteractive flows.
- [ ] **AR-508** Scoped MCP tools/resources; read/propose by default, owner-gated mutation.
- [ ] **AR-509** Versioned management API, OpenAPI, Go/TypeScript clients; workload identity and event hooks.
- [ ] **AR-510** Progressively disclosed skills, examples, migration guides and DX tests.

## Exit gate

- [ ] New user completes verified first inference in <5 min target; no secret in UI/session/config diff.
- [ ] Same policy semantics and permissions across surfaces; contract and accessibility checks.
- [ ] Runtime config rollback tested on macOS, Windows and Linux supported targets.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
