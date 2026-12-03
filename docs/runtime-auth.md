# Runtime and authentication compatibility

All rows below are verification targets, not claims of supported authentication or inference. Verify current official docs, runtime version, entitlement, deployment type, permitted auth method, token owner, revocation, background use, endpoints, cache scope and live test results. Revalidate on version/terms changes.

| AgentKit adapter | Candidate integration |
| --- | --- |
| claude-code | Anthropic Messages API/BYOK, permitted custom endpoint; native login remains runtime-owned |
| codex | OpenAI Responses API/BYOK, official gateway OAuth where supported |
| agy | Runtime-native config/auth where officially supported |
| dsh | DeepSeek API and runtime config |
| grok | xAI API and official runtime auth |
| cursor | Verify custom-provider availability and protocol by version |
| omp | Verify native provider configuration and auth |
| opencode | Custom providers, documented API/OAuth flows |
| pi | Custom providers, model catalog and authorized auth adapter |
| portable | API/CLI integration; not a distinct runtime |

Three independent auth layers: caller -> Router (scoped API key, OAuth PKCE/device flow where applicable, workload identity); Router -> provider (official API keys/service accounts/approved OAuth); user -> native runtime (provider-supported login, credential remains in permitted scope). Do not equate native login to permission to proxy subscription tokens. Use least privilege, encrypted protected storage, refresh concurrency controls, exact redirect validation, revocation, no token in URLs/logs. Never harvest tokens or cookies or imitate first-party clients. A denied, exhausted or revoked shared entitlement is not bypassed through another identity.

Matrix result schema: runtime/version, provider/account plan, deployment local/self-hosted/hosted, official evidence URL/date, auth path, token owner/scope, allowed operations, concurrency/quota pool, refresh/revoke, retention/cache support, conformance evidence SHA, support status verified/experimental/unsupported/unverified, reason. Unknown means disabled.

Primary references: [OAuth security BCP RFC 9700](https://www.rfc-editor.org/info/rfc9700/), [Anthropic legal/compliance](https://code.claude.com/docs/en/legal-and-compliance), [OpenAI terms](https://openai.com/policies/terms-of-use/), [OpenAI developer docs](https://developers.openai.com/). Recheck at P0 and release.
