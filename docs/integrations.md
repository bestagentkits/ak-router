# Interfaces and ecosystem

Proposed contracts; no endpoints or commands implemented yet.

## Surfaces
Inference: OpenAI /v1/chat/completions, /v1/responses; Anthropic /v1/messages; Gemini-native where verified. Management: versioned connections, catalog, quota, usage, cache, policy, audit, evals, recommendations and health. OpenAPI and generated/tested Go/TypeScript clients. OAuth discovery/token/revoke/device paths only when implemented to standard. Separate management and inference scopes.

CLI: `ak router setup|start|stop|status|connect|dashboard|doctor`, `accounts list`, `models list`, `quota`, `usage`, `cache`, `explain`, `policy show|propose|simulate`, `eval run`, `recommendations`. JSON output, typed errors, exit codes, explicit confirmation, safe preview/rollback. No secret echo.

MCP: router_status, router_accounts_list, router_models_list, router_quota, router_usage, router_cache, router_explain, router_policy_show, router_policy_propose, router_policy_simulate, router_privacy_scan, router_eval_run, router_recommendations, router_doctor. Default read/propose. Mutations require scope and approval; no plaintext credential tool. Skills (names provisional): ak:router, ak:router-debug, ak:router-optimize, ak:router-eval, reuse existing secrets skill where appropriate. Progressive disclosure, avoid context bloat.

Desktop: native Router module, daemon/tray, runtime detection, account connection wizard, consent/reconnect, config diff and rollback, aliases/policy simulation, quota/cache/usage, privacy events and approvals, evals/recommendations. Reuse existing Wails APIs and shared UI components; standalone web UI uses same contracts. Show unknowns instead of invented quota percentages.

## Ecosystem responsibilities
- AgentKit: runtime registry/config, desktop, skills, workflow metadata and analytics; avoid duplicate analytics database semantics.
- AK Vault: credential references, consent, broker grants, leases, secret audit and secure input. Local operation first; cloud readiness gated.
- CloudHarness: run-scoped model profile, workload identity, budget guard, existing egress controls, task outcomes and traces.
- TOSE Cloud Agents: provision per-workspace/per-run endpoint, grant and revocation, enforce network policy, correlate inference and infrastructure spend.
- Dewee: integrate as optional provider/gateway capability; preserve tenant controls, billing/credits, hosted control plane and reconcile ledger. Distinguish response cache from provider prompt cache.
- AgentKit docs: installation, migration, capability/support matrix, reference API, examples and threat model.

No forced shared deployment; use stable contract and staged integration with existing gateways as rollback. No weakening network, budget or account/tenant boundaries. Each product must validate its own legal/hosting and security gates. Local standalone operation does not require a cloud account.
