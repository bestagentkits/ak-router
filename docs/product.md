# Product brief

Status: proposed design, 2026-12-03.

## Problem
Agents face fragmented provider accounts, uncertain quotas, interruptions, cache loss, exposure of sensitive context and poor visibility into actual task outcomes. A gateway can normalize inference and enforce policy at a useful boundary, but cannot secure traffic that bypasses it.

## Users and value
Personal builders: one local setup, native runtime sign-in, transparent cost and recovery.
Teams: scoped model access, workspace policy, data boundaries, auditable usage.
Agent developers: stable protocols, SDKs, machine-readable errors and evals.
Agent operators: cost per completed task, cache affinity, controlled recovery and evidence-backed recommendations.

## Requirements
R1 authorized multiple provider/account support, quota pool awareness, session-safe failover.
R2 native API/OAuth for supported runtimes with explicit eligibility by deployment and version.
R3 Privacy Shield, partial masking when safe, stable references, scoped secret use without model disclosure.
R4 deterministic policy plus optional System One; natural-language authoring compiled to reviewed policy.
R5 provider-specific cache TTL, locality, retention, cost, switching penalty and uncertainty.
R6 unified telemetry, task outcome correlation, evaluations, recommendations, simulation and rollout.
R7 native Desktop; API, MCP, CLI, SDK and Skills; independent self-hosting.
R8 incremental integration with AK Vault, AgentKit, CloudHarness, TOSE and Dewee.
R9 measurable UX/AX/DX, data minimization, transparent provenance and safe defaults.

## Non-goals
No quota evasion, unauthorized account sharing, unofficial token collection, generic model marketplace, model fusion, hosting inference models, or new billing system in initial scope. Do not replace all existing product gateways or require a centralized SaaS account. Do not promise universal protection from arbitrary agent actions.

## Proposed release targets
All mandatory protocol, policy and isolation fixtures pass; zero secret-canary leakage on defined corpus; >=99% recovery for recoverable injected faults; P95 <=20 ms incremental fast-path overhead on defined small-payload benchmark (excludes external inference); first supported inference in <5 minutes; target >=15% reduction in total cost per successful task with <=2 percentage-point quality loss on eligible held-out workloads. These are targets, not measured results. Establish baseline, confidence, hardware, sample size and exclusions in P0/P6. Never sacrifice security or completion quality to hit a cost target.
