# P6: Evals and continuous improvement

Status: planned, not accepted.

**Dependencies:** P4 shadow + P5 basic surfaces; instrumentation starts P1

**Deliverable:** Outcome-driven optimization with reproducible evidence and human-controlled rollout.

## Work items

- [ ] **AR-601** Versioned inference event schema and deduplication/reconciliation with runtime analytics.
- [ ] **AR-602** Trace correlation with session, task, skill, workflow phase, attempt and outcome.
- [ ] **AR-603** Model performance profiles including confidence, sample size and workload strata.
- [ ] **AR-604** Versioned datasets, deterministic graders, human feedback and calibrated LLM judges.
- [ ] **AR-605** Cost per successful task including all attempts; distinguish actual billing vs estimates/subscriptions.
- [ ] **AR-606** Protocol, cache, privacy utility, fault recovery, quality and hard-policy evals.
- [ ] **AR-607** Evidence-backed recommendations with risk, savings range, tradeoffs and rollback.
- [ ] **AR-608** Offline replay and clearly labeled counterfactual estimates.
- [ ] **AR-609** Observe -> shadow -> canary -> active; automatic rollback on guardrail regression.
- [ ] **AR-610** Export sanitized reports and reproducible benchmark manifests.

## Exit gate

- [ ] Held-out comparisons with fixed workload, model versions, prices and confidence; target >=15% lower cost per successful task on eligible workloads with <=2pp quality loss.
- [ ] If underpowered or no improvement, record insufficient evidence; retain baseline.
- [ ] Recommendation cannot mutate security policy or budgets without human approval.

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
