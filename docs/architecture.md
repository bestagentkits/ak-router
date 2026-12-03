# Architecture (proposed)

## Boundaries
One logical routing core and versioned interfaces, multiple deployment shapes. Local daemon with authenticated loopback/IPC and a small durable store first; self-hosted/private deployment later. Go + SQLite + shared React UI is a candidate, not a decided engine. Separate management and inference authorization. Avoid distributed dependencies until measurements justify them.

Ingress adapters parse client-native protocol; preserve structured message, tool, streaming, reasoning and usage semantics. Authenticate principal/workload; evaluate data policy locally and sanitize before **any** external classifier/provider/logging. Filter eligible destinations deterministically. System One can rank only eligible candidates using minimized context. Scheduler selects model/endpoint/account and reserves budget; resolve provider credential in trusted adapter; translate; verify final egress (body and headers) and send. Record bounded usage/outcome events, reconcile reservation, release resources.

## Shared entities
Tenant, Principal, Workload, RuntimeCapability, Provider, ModelVersion, Endpoint, Account, CredentialRef, Entitlement, QuotaPool, RouteAlias, SessionBinding, CacheObservation, PolicyVersion, BudgetReservation, DecisionTrace, InferenceEvent, TaskOutcome. Use immutable IDs and versioned schemas; model alias != model version; credential != entitlement != quota pool. No raw secret in registry.

## Auth and failover
Respect actual shared quota and provider retry/reset signals. Retry only classified recoverable operations within total deadline, budget and grant. Queue, backoff with jitter and circuit breakers for transient failures. Do not retry invalid request, refusal, revoked consent or forbidden destination as if transient. No account rotation to circumvent provider limits. Pin session/model/endpoint where needed; no replay after partial output or potentially executed tools without checkpoint/idempotency evidence. Expose explicit interrupted/unknown-completion state and coordinate with harness. Treat provider-specific reasoning/state as opaque; safe migration only when verified.

## Policy
Precedence: non-overridable security/entitlement restrictions -> tenant/user grants -> project restrictions (may narrow, never expand) -> workflow preferences -> model recommendation. Natural-language DECISIONS.md authoring compiles to typed rules with schema validation, dry-run, human approval, version history and rollback. Deterministic default on classifier timeout/uncertainty; if no eligible route, return actionable deny. Classifier has a fixed authorized route and independent budget; no recursive auto-routing. Detect prompt injection as data, not policy instruction.

## Cache intelligence
Separate provider prefix/KV caches, decision cache and optional response cache (off initially; separate threat model). Registry records actual provider/model scope, supported TTL/refresh, pricing, retention restrictions and provenance. Ledger key includes tenant-keyed digest of sanitized canonical prefix, provider endpoint, model version, cache/quota scope, privacy version, session binding and relevant options; exact key defined per adapter. Track observed tokens read/written, timestamps, expiry estimate/confidence and invalidation. No raw prompts in ledger. Stable references within authorized session reduce prefix churn. Rotate/invalidate on policy, grants, identity or mapping changes.

Score eligible candidates by expected full-task cost: ordinary input + expected cache read/write/miss + output + classifier + retries/rework + switching/context recreation, weighted by completion probability/latency and quality floor. Record observed vs estimated data. Prefer warm affinity when beneficial; reevaluate on task/phase boundary, cache expiration, health or quality change. Hysteresis and minimum benefit prevent thrashing. No background cache warming or extended retention without explicit policy permission. Cache hit is probabilistic unless provider proves otherwise.

## Interfaces
See [integrations](integrations.md), [security](security.md) and [runtime auth](runtime-auth.md). All schemas versioned; compatibility and deprecation windows defined in P0. Default to safe degradation and explicit unsupported states.
