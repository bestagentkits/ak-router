# Agent instructions

Start with README.md, docs/product.md, docs/architecture.md, docs/security.md and plans/plan.md; read the current phase file and linked epic. This repository is initially documentation-only.

- Work on one accepted phase at a time. P0 is a feasibility spike, not authorization to build the entire product. Record ADRs and obtain owner go/no-go before subsequent phases. Do not mark tasks done without reproducible evidence and exact commit SHA.
- Prefer small reversible changes, reuse mature components and shared versioned contracts, and avoid parallel duplicate gateway implementations.
- No raw secret, OAuth token, prompt, tool argument or customer data in logs, tests, screenshots, issues or traces. Use synthetic canaries. Never request a secret in chat.
- Native auth only within provider permissions; never scrape cookies, spoof first-party clients, reuse unauthorized subscription credentials or circumvent usage controls. Unknown permission means unavailable.
- Hard policy, budget, identity, data retention and isolation precede model recommendations and cache optimization. Fail closed for sensitive data when inspection is unavailable.
- A secret reference is not authorization. Broker operations are narrowly scoped and never expose raw credentials to models. Do not promise non-disclosure for arbitrary untrusted subprocesses.
- Do not change production, provider billing, consent, grants, rollout flags or vault GA status without explicit approval and release evidence.
- Test streaming, cancellation, tool calls, quota races, session boundaries, cache cost, negative authorization and rollback. Do not claim compatibility based on adapter presence alone.
- Every PR: scope, changes, tests actually run, evidence, risks, rollback and remaining gaps. Security-sensitive details belong in private disclosure, not public issues.
- Never add an automation label or assign unrelated work without explicit instruction. Update the master epic and plan as evidence is accepted.
