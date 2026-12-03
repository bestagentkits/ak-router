# Observability, evaluations and continuous optimization

## Event contract
Versioned event_id (dedupe), trace_id, span/attempt, opaque tenant/workload/session/task/skill/phase IDs, runtime/model/endpoint/account alias and quota scope, policy version, reason codes, sanitized outcome, timestamps, latency/TTFT/throughput, status/error category, input/output/cache-read/cache-write token counts with measurement source, price snapshot/currency and actual vs estimated spend, reservation/reconciliation, cache TTL estimate, fallback/retry count, privacy action category (never raw match). Bounded fields; no raw prompts, responses, tool arguments or credentials. Distinguish usage from subscription fee; report unknown price or quota as unknown. Correlate with AgentKit analytics, harness task results and tests without double counting. Tenant-scoped IDs, retention controls and opt-in sharing.

## Evals
Protocol fixtures: streaming (SSE/cancellation), tools, structured output, usage and errors; differential against direct provider contract.
Recovery: fault injection, 429/timeout, shared quota, partial-stream interruption, idempotency, checkpoint, revoked grants.
Cache: cold/warm, exact-prefix mutation, TTL expiry, endpoint changes, mask stability, switching cost. Compare sticky and round-robin plus adaptive.
Privacy: seeded secrets in nested/encoded/split payloads, scanner failures, denied refs, cross-tenant leakage, output filtering and task utility.
Quality: held-out code fixes/tests, classification, translation, long workflow and tool tasks; deterministic graders plus human feedback/calibrated LLM judges.
UX/AX/DX: first inference time, completion, recovery, integration time, protocol parity and accessibility.
Performance: P50/P95 overhead with payload size, concurrency, hardware and scanner/decision paths stated.

## Economics
North star = sum of actual/estimated costs of all attempts, including failures, divided by number of successfully completed tasks at quality floor. Report completion rate, time, rework, coverage and uncertainty alongside. Do not estimate savings by comparing list prices alone. Use fixed versions, workload distribution, price snapshot and repeated runs; paired comparisons and confidence intervals where possible. Separate observed measurements from counterfactual estimates. Record insufficient_evidence if underpowered.

## Improvement loop
Observe -> evaluate -> evidence-backed recommendation -> simulate -> shadow -> limited canary -> approved active -> rollback/monitor. Recommendations specify workload/sample size, expected savings range, impact/risk, confidence, policy diff and rollback. Deterministic hard policy always active. No automatic security relaxation, budget expansion or credential permission changes. Hold out evaluation datasets and guard against feedback bias; keep raw evaluation content local or explicitly approved.

## Release evidence
Record exact commit SHA, environment, commands, fixtures, seed, sample sizes, baseline, results, failures, artifact location and owner decision. No benchmark claim until measured.
