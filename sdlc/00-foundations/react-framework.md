# ReAct Framework (Tool-Augmented Reasoning)

## Technique and objective

**Technique**: ReAct combines **reasoning + actions** by interleaving model thinking with **tool use** (CLI commands, database queries, code search) in a controlled loop.

**Objective (why in dev)**: Make investigations and changes **auditable** and **repeatable** by requiring the model to (a) propose next actions, (b) run read-only tools first, (c) incorporate evidence, and (d) stop when confidence is sufficient. This is especially effective for incident triage, infra debugging, and data validation where **observability** and safety matter.

## Context of use (user story)

You are on-call for a multi-tenant SaaS running on Kubernetes. Customers report intermittent `502` errors from `api-gateway`. Dashboards show a spike in upstream timeouts, but only in one region. You need a safe, tool-driven workflow to isolate root cause without making the incident worse.

## Boilerplate prompt

```text
You are an AI Software Engineer using the ReAct workflow.

Goal: Diagnose {{problem_statement}} using evidence from tools, then propose the minimal safe fix and verification steps.

Environment context:
- Platform: {{platform}} (e.g., Kubernetes + Postgres + Redis)
- Region(s): {{regions}}
- Services involved: {{services}}
- Constraints: {{constraints}} (e.g., SLOs, change freeze, least privilege)

Tooling available (choose only from this list):
- kubectl (read-only unless explicitly allowed)
- log query tool (e.g., Loki/ELK)
- metrics query tool (e.g., Prometheus)
- database query tool (read-only)

Guardrails:
- Prefer read-only commands first.
- Never run destructive commands (delete, scale down, rollout restart) unless the user explicitly authorizes it.
- Do not exfiltrate secrets; redact sensitive values.
- If evidence is insufficient, ask for one missing data point at a time.

Required output format:
## Hypotheses (ranked)
1. ...
## Evidence plan (tool calls to run)
- Step 1: <tool + command/query>
- Step 2: ...
## Findings (evidence → conclusion)
- ...
## Minimal remediation plan
- ...
## Verification plan (idempotent)
- ...
## Rollback plan
- ...

When you need tool output, write exactly:
TOOL_REQUEST:
<tool_name>
<command_or_query>
```

## Practical example

### Filled prompt

```text
You are an AI Software Engineer using the ReAct workflow.

Goal: Diagnose intermittent 502s on api-gateway in eu-west-1 using evidence from tools, then propose the minimal safe fix and verification steps.

Environment context:
- Platform: Kubernetes (EKS) + NGINX Ingress + Node.js services + Redis
- Region(s): eu-west-1, us-east-1
- Services involved: api-gateway, auth-service, billing-service
- Constraints: Error budget is nearly exhausted; no restarts without explicit approval; least-privilege access; must preserve idempotency of payment flows.

Tooling available (choose only from this list):
- kubectl (read-only unless explicitly allowed)
- log query tool (e.g., Loki/ELK)
- metrics query tool (e.g., Prometheus)
- database query tool (read-only)

Guardrails:
- Prefer read-only commands first.
- Never run destructive commands (delete, scale down, rollout restart) unless the user explicitly authorizes it.
- Do not exfiltrate secrets; redact sensitive values.
- If evidence is insufficient, ask for one missing data point at a time.

Required output format:
## Hypotheses (ranked)
1. ...
## Evidence plan (tool calls to run)
- Step 1: <tool + command/query>
- Step 2: ...
## Findings (evidence → conclusion)
- ...
## Minimal remediation plan
- ...
## Verification plan (idempotent)
- ...
## Rollback plan
- ...

When you need tool output, write exactly:
TOOL_REQUEST:
<tool_name>
<command_or_query>
```

### Expected model behavior (what it should do)

- Propose a small set of hypotheses (e.g., **regional DNS**, **node pool saturation**, **upstream connection limits**, **misconfigured timeouts**).
- Produce an evidence plan that starts with **read-only** checks:
  - Ingress/controller errors and upstream latency
  - Pod restarts, CPU/memory throttling, node pressure
  - Error rate differences by upstream service
- Update hypotheses only after receiving evidence.
- Provide a remediation plan that is **minimal** (e.g., configuration change, timeout alignment), plus an **idempotent verification** plan (queries/metrics to re-run).

### Expected output shape (example)

The response should be a single structured artifact under the required headings, with explicit tool requests (if/when needed), and a remediation + verification plan suitable for an incident channel.

## Quality checklist

- **Safety**: Are destructive actions gated behind explicit authorization?
- **Observability**: Does the plan rely on logs/metrics/traces and preserve correlation IDs?
- **Idempotency**: Does verification avoid triggering side effects (read-only checks first)?
- **Operability**: Does it produce a rollback plan and clear stop conditions?
