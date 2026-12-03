# P8: Production hardening and OSS release

Status: planned, not accepted.

**Dependencies:** P1–P7 accepted for advertised release scope

**Deliverable:** Supported, secure, reproducible distribution and staged GA.

## Work items

- [ ] **AR-801** Security review, fuzzing, dependency and adversarial tests.
- [ ] **AR-802** Load, soak, fault injection and resource limits on documented hardware.
- [ ] **AR-803** Backup/restore, forward/backward migrations and retention deletion.
- [ ] **AR-804** Signed builds, provenance, SBOM, dependency/license scanning.
- [ ] **AR-805** macOS/Windows/Linux binaries, Docker and ak CLI integration.
- [ ] **AR-806** Alerts, sanitized support bundles, privacy-safe diagnostics.
- [ ] **AR-807** Version compatibility, upgrades, staged rollout, rollback and kill switches.
- [ ] **AR-808** OSS contribution, docs, responsible disclosure and governance.
- [ ] **AR-809** Release evidence at exact SHA, explicit GA scope and owner approval.

## Exit gate

- [ ] All mandatory fixtures, negative authorization and regression tests pass at release SHA; zero unresolved Critical/High in advertised scope.
- [ ] Rollback, backup restore and incident drills completed; documented SLOs and compatibility matrix.
- [ ] No GA claim for unverified runtimes, auth modes, providers or security features.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
