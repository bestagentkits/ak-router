# Master implementation plan

Status: proposed; no implementation or phase acceptance yet. All task IDs are planning identifiers, not GitHub issue numbers. The master epic links to this plan. Only start a new phase when its dependencies and owner acceptance are satisfied. P1/P2 parallel; P3 local development can overlap P2 but cloud release is gated. P5 surfaces may land incrementally; instrumentation starts P1; active adaptive promotion requires P6 evidence.

| Phase | Goal | Depends on |
| --- | --- | --- |
| [P0](phase-p0.md) | Architecture and feasibility | None |
| [P1](phase-p1.md) | Gateway foundation and native auth | P0 accepted |
| [P2](phase-p2.md) | AK Vault GA readiness | P0 accepted; parallel with P1 |
| [P3](phase-p3.md) | Privacy Shield and Secret Broker | P1; local-only development can overlap P2; hosted use requires relevant P2 gates |
| [P4](phase-p4.md) | Adaptive cache-aware routing | P1 and P3 safety boundary |
| [P5](phase-p5.md) | Desktop, API, MCP, CLI, SDK and Skills | P1; P3/P4 capabilities exposed only when gated |
| [P6](phase-p6.md) | Evals and continuous improvement | P4 shadow + P5 basic surfaces; instrumentation starts P1 |
| [P7](phase-p7.md) | Ecosystem integration | P3/P4/P5; P2 for hosted secrets; P6 for active adaptive rollout |
| [P8](phase-p8.md) | Production hardening and OSS release | P1–P7 accepted for advertised release scope |

## Definition of done
For each phase: link exact commit SHA and PRs, executed tests/commands/results, synthetic fixtures or approved live checks, documented negative cases, compatibility/support matrix, security/privacy and operational impact, rollback, residual risks and owner go/no-go. Checkboxes are not evidence. Do not auto-enable subsequent phases or apply broad automation labels.

## Integration dependencies
Track existing AK Vault #8 and relevant security gates rather than duplicate GA work. Coordinate follow-up work with AgentKit, CloudHarness, TOSE, Dewee and docs maintainers after the shared contract is accepted. No changes to their production services are authorized by this plan.

## Global acceptance (proposed)
Use measurable acceptance targets in [product scope](../docs/product.md), [security](../docs/security.md) and [evals](../docs/evals.md). Nine runtime adapters are verification targets, portable is not a runtime. Document unsupported paths and exact tested versions. No promise of universal OAuth or failover. No release until scoped gates pass. If P0 shows no distinct value, stop or reduce scope.

## Evidence template
- Phase / work item:
- Commit / environment / versions:
- Baseline and commands:
- Results and artifact links:
- Known gaps / security review:
- Rollback:
- Decision: proceed / revise / stop; approver and date:
