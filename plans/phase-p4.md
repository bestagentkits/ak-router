# P4: Adaptive cache-aware routing

Status: planned, not accepted.

**Dependencies:** P1 and P3 safety boundary

**Deliverable:** Deterministic enforcement plus optional System One; optimize whole-task cost and continuity.

## Work items

- [ ] **AR-401** Share semantic decision contracts; TypeSafe/Jev, Cloudflare/Clef, OpenRouter and compatible adapters with validated IDs and credentials.
- [ ] **AR-402** Natural-language policy authoring -> typed, versioned, validated policy; diff, simulate, approval and rollback.
- [ ] **AR-403** Hard constraints: data policy, entitlement, capability, budget, quota, retention, tenant isolation.
- [ ] **AR-404** Task classification using minimal sanitized signals, eligible candidates only and bounded confidence.
- [ ] **AR-405** Provider/model-specific cache registry: scope, exact-prefix requirements, TTL/refresh semantics, pricing and uncertainty.
- [ ] **AR-406** Tenant-keyed prefix digests, cache ledger, session affinity, observed cache reads/writes and expiration.
- [ ] **AR-407** Rank expected cost per successful task including cache misses/writes, output, retry, latency and quality.
- [ ] **AR-408** Switching penalty, hysteresis, safe checkpoint migration and no cache warming against retention policy.
- [ ] **AR-409** Shadow decisions, reason codes, offline replay and explainability.
- [ ] **AR-410** Deterministic default/timeout/failure path; no recursive decision calls; independent classifier budget.

## Exit gate

- [ ] Multi-turn evals compare sticky, round-robin and adaptive; report cold/warm and TTL expiry, cost, quality and latency.
- [ ] Hard constraints cannot be overridden by model output; classifier outage and timeout tested.
- [ ] Do not promote adaptive policy until held-out quality and cost gates pass (P6).

## Evidence and approval

Use the evidence template in [master plan](plan.md). Link the exact SHA, executed checks and any blocked or unsupported path; record rollback and owner decision. No gate is passed until reviewed. Do not enable production or advance scope on incomplete evidence.
