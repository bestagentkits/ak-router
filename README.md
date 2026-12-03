# AgentKit Router

**Open-source, privacy-first, cache-aware AI gateway for agent runtimes.**

AgentKit Router aims to make agent inference useful, reliable, secure, economical and easy to operate. It is designed to work independently and integrate deeply with AgentKit Desktop, the `ak` CLI, AK Vault, TOSE Cloud Agents, Dewee and CloudHarness.

> Status: design/bootstrap only. There is no runnable gateway yet. The implementation engine, provider compatibility and performance claims are subject to Phase 0 evidence. Do not use this repository to protect production credentials today.

## Product direction

- Multiple authorized provider connections and accounts, native OAuth/API authentication where explicitly supported, quota-aware scheduling and safe recovery.
- Privacy Shield with policy-controlled partial masks, stable typed secret references and a capability-bound Secret Broker that uses credentials without exposing values to the model.
- Cache-aware, task-aware selection with System One (Jev/TypeSafe, Clef/Cloudflare, OpenRouter and compatible classifiers), deterministic policy enforcement and explainable decisions.
- Outcome-oriented telemetry, evals, recommendations and controlled policy rollout.
- Local-first standalone gateway and Desktop experience; versioned API, MCP, CLI, SDK and Skills.

**North star:** total cost per successfully completed task at an acceptable quality, safety and latency level.

```mermaid
flowchart TD
  A[Agent runtimes / Desktop / API] --> B[Authenticated ingress]
  B --> C[Privacy Shield and Secret Broker]
  C --> D[Hard policy and System One]
  D --> E[Cache / quota / session-aware selection]
  E --> F[Final egress validation]
  F --> G[Authorized providers / local inference]
  V[AK Vault] --> C
  E --> H[Telemetry / outcomes / evals]
  H --> I[Recommendations / simulation / approvals]
  I --> D
```

## Read first

| Document | Purpose |
| --- | --- |
| [Product scope](docs/product.md) | Goals, users, non-goals and success criteria |
| [Architecture](docs/architecture.md) | Boundaries, contracts, failover, cache and policy |
| [Security and privacy](docs/security.md) | Threat model, secret-use contract, release gates |
| [Runtime and auth matrix](docs/runtime-auth.md) | Verification plan for native integrations |
| [Interfaces and integrations](docs/integrations.md) | Desktop, CLI, MCP, API, SDK, Skills and ecosystem |
| [Evals and observability](docs/evals.md) | Metrics, baselines and rollout |
| [Research and ADR](docs/research.md) | Reuse candidates and Phase 0 decision |
| [Implementation plan](plans/plan.md) | P0–P8, work items, dependencies and evidence gates |
| [Agent instructions](AGENTS.md) | Fresh-context execution guardrails |
| [Security reporting](SECURITY.md) | Responsible disclosure |

## Scope and license

MIT. Use only official or explicitly authorized provider interfaces and entitlements. This project is not a mechanism for bypassing provider usage limits, sharing subscriptions without authorization or collecting unofficial login tokens.

No dependency on an AgentKit account is intended for local standalone operation.
