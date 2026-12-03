# Research and Phase 0 decision record

Status: discovery, 2026-12-03. Initial research identified existing solutions; source review and claims must be refreshed in P0. Do not assume absence of a feature from a README. No benchmark or security certification yet.

| Candidate | What to investigate |
| --- | --- |
| [9Router](https://github.com/decolua/9router) | Account/pool model, combo UX, protocol translators and usage views |
| [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | Go SDK and middleware, streaming, authorized auth, public API boundaries |
| [OmniRoute](https://github.com/cheaper-inference/OmniRoute) | Adaptive/semantic routing, privacy guardrails, System One and evals; full source review required |
| [Bifrost](https://github.com/maximhq/bifrost) | Go gateway, extension points, performance and OSS/enterprise boundary |
| [LiteLLM](https://github.com/BerriAI/litellm) | Protocol/guardrail, spend, retry/fallback and operational baseline |
| [Portkey](https://github.com/Portkey-ai/gateway) | Routing configuration and policy surfaces |
| [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) | Semantic signals, policy, masking and decision architecture |
| [RouteLLM](https://github.com/lm-sys/RouteLLM) | Quality-cost routing evaluation |
| [Presidio](https://github.com/microsoft/presidio) | Local PII detection/anonymization tradeoffs |

Existing ecosystem: [AgentKit](https://github.com/bestagentkits/agentkit), [AK Vault](https://github.com/bestagentkits/ak-vault), [CloudHarness](https://github.com/bestagentkits/cloud-harness-mcp), [TOSE](https://tose.sh), [Dewee](https://dewee.sh). Compare common gateway, decision, analytics, credential and UI contracts without publishing private implementation details.

Cache semantics sources to verify per model/version: [Anthropic prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching), [DeepSeek context caching](https://api-docs.deepseek.com/guides/kv_cache/), [OpenRouter sticky routing](https://openrouter.ai/blog/tutorials/prompt-caching-sticky-routing/). No universal TTL, cache scope or price.

## ADR-0001 (pending)
Question: reuse existing gateway as sidecar/SDK, selectively reuse components, or build thin core?
Compare: license and dependency risks, supported official API paths, protocol fidelity, ingress/egress interception, scoped credentials, streaming/cancel, cache observability, performance, operability, UX and maintenance. Require same fixtures and permission-safe tests. Record alternatives rejected and why, expected ownership burden, proof-of-concept SHA and go/no-go. Go/SQLite are hypotheses. Stop or narrow if upstream integration delivers equivalent value. Do not commit a fork or choose production engine until reviewed.
