# Privacy Shield, Secret Broker and threat model (proposed)

## Trust boundaries
Trusted: authorized local daemon/broker, approved vault device or workload, narrowly scoped provider connector, operator-approved policy. Untrusted: model output, external tool results, repository configuration, arbitrary agent code, network, caller-supplied metadata, attachments and plugins. Even a hosted gateway may see plaintext during processing: document transit and storage separately.

## Processing contract
1. Authenticate principal/tenant/workload; apply data classification to structured input locally before external decision calls.
2. Detect known secrets by scoped exact match and local rules; format/entropy/PII and custom rules supplement, not guarantee detection. Parse relevant message/tool/attachment fields, enforce size limits; unsupported sensitive payloads block or route locally under policy.
3. Use partial masking only where policy explicitly permits and entropy remains sufficient. Prefer typed opaque refs for short secrets, passwords, OTPs and recovery codes. Metadata itself can be sensitive; show minimum allowed label, kind, purpose, masked hint and use instruction. Synthetic example: `OPENAI_API_KEY=[API_KEY_01]` with `secret_ref=sec_demo`; trusted UI may show a permitted hint such as `sk-••••xyz9`. Do not expose partial values to external models by default.
4. Map refs in authorized session/tenant scope with stable pseudonyms, encrypted storage or bounded memory, TTL, rotation and deletion. Refs are not capabilities. Never globally correlate tenants.
5. Broker validates caller, grant, destination, connector, operation, scope, TTL, budget and purpose. Resolve secret only inside trusted execution boundary; inject to approved upstream header/transport. Return bounded sanitized output. Never expose plaintext through MCP, CLI output, model tool arguments, logs or policy traces.
6. Recheck after translation and before every external egress. Filter responses, stream chunks, errors, traces and tool outputs. Block or use private route when scanner fails. Do not send raw sensitive payload to a cloud detector.

## Example agent interface (proposed)
```json
{"secret_ref":"sec_demo","connector":"openai","operation":"list_models","purpose":"Verify connectivity"}
```
Description/request/use/approval/input/audit operations return status and permitted metadata only. User enters values in trusted UI, not chat. A scoped reference can be used only with an authenticated, authorized grant. No arbitrary URL or generic shell passthrough with secrets; bind credentials to approved host/operation, block redirects and SSRF, apply egress policy. Arbitrary subprocess injection is a weaker mode and must not be described as never revealing credentials to agents.

## Threats and tests
Cross-tenant references, revoked grants, replay, confused deputy, malicious connectors, DNS rebinding, SSRF, hostile project configs, prompt injection, credential forwarding, encoded/split/partial secret output, cache poisoning/cross-tenant inference, concurrency races, crash dumps and telemetry. Use synthetic canaries in request bodies, classifier payloads, logs, traces, tool results and exports; test invalidation and deletion. Detection is best effort; untested modes are not advertised. Router protects only mediated traffic; strict enterprise claims require independently enforced network/sandbox boundaries.

## Vault readiness
Use local Vault first. Coordinate cloud sync, remote MCP, leases and broker hardening with existing [AK Vault GA epic](https://github.com/bestagentkits/ak-vault/issues/8). Recheck current release gates rather than assuming deployed means GA. Require release-specific threat model, scope/identity binding, revocation, recovery, disclosure scans, capacity, rollback and owner/security sign-off; independent review recommended. No production credentials in unaccepted cloud surfaces. A lease to an untrusted process can expose plaintext; revocation cannot claw back already delivered secrets. No zero-knowledge-in-transit claim unless independently demonstrated.

## Retention and governance
No raw prompt/response storage by default. Opt-in diagnostic captures must be scoped, sanitized, time-limited and access-controlled. Keep audit and usage separate; signed/versioned releases and private disclosure. Verify every advertised deployment boundary. No unresolved Critical/High in GA scope.
