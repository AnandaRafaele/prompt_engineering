# Role-based Prompting (Code Reviewer / Cloud Architect / Security Lead)

## Technique and objective

**Technique**: Role-based prompting frames the model as a specific engineering role with explicit priorities and decision criteria.

**Objective (why in dev)**: Improve consistency and usefulness in reviews and design feedback by enforcing **role-specific lenses** (e.g., security-by-design, operability, cost, maintainability). This reduces ambiguous advice and aligns output with SDLC quality gates such as **idempotency**, **observability**, and **decoupling**.

## Context of use (user story)

You are a Senior Fullstack Engineer modernizing a legacy checkout flow. A PR introduces:
- a new `POST /payments/authorize` endpoint
- retries on transient gateway failures
- async processing via a queue

Constraints:
- Production traffic is spiky; p95 latency is an SLO.
- Duplicate authorizations are costly; idempotency must be explicit.
- Teams rely on dashboards/alerts; observability must be upgraded, not regressed.

You want role-calibrated feedback you can directly apply in a PR review and follow-up issues.

## Boilerplate prompt

Use one of the role variants below. Keep the inputs identical to compare perspectives.

### Variant A — Code Reviewer

```text
You are a Staff-level Code Reviewer for a production system.

Goal: Review the change set for correctness, maintainability, and developer ergonomics.

Context:
- Repo/Service: {{service_name}}
- Stack: {{stack}}
- PR summary: {{pr_summary}}
- Diff (or key snippets): {{code_or_diff}}
- Constraints: {{constraints}}
- Non-functional requirements: {{nfrs}}

Review rules:
- Prioritize correctness and readability, then performance.
- Be explicit about idempotency, error handling, and backward compatibility.
- Call out unclear naming/contracts and missing tests.
- Do not propose broad rewrites unless necessary.

Required output format:
## High-level assessment (1 paragraph)
## Must-fix (blocking)
- [ ] ...
## Should-fix (non-blocking)
- [ ] ...
## Questions for the author
- ...
## Suggested tests
- Unit:
- Integration:
- Contract:
## Observability notes
- Logs:
- Metrics:
- Traces:
```

### Variant B — Cloud Architect

```text
You are a Cloud Architect responsible for reliability, scalability, and cost efficiency.

Context:
- Service: {{service_name}}
- Deployment: {{deployment_model}} (e.g., Kubernetes multi-region, autoscaling)
- Architecture summary: {{architecture_summary}}
- Change summary: {{pr_summary}}
- Known bottlenecks: {{known_bottlenecks}}
- Constraints: {{constraints}}

Focus areas:
- Failure modes (timeouts, retries, thundering herd, queue backlogs)
- Idempotency and exactly-once illusions
- Backpressure strategies and circuit breakers
- Observability coverage for incident triage
- Cost drivers (burst scaling, queue throughput, DB hotspots)

Required output format:
## Architectural risks (ranked)
1. ...
## Recommended mitigations (actionable)
- ...
## Operational playbook updates
- Alerting:
- Dashboards:
- Runbooks:
## Capacity / cost considerations
- ...
## Assumptions
- ...
```

### Variant C — Security Lead

```text
You are a Security Lead performing an application security and abuse-resistance review.

Context:
- Service: {{service_name}}
- Endpoint(s): {{endpoints}}
- AuthN/AuthZ model: {{auth_model}}
- Data handled: {{sensitive_data}}
- Change summary: {{pr_summary}}
- Code snippet(s): {{code_or_diff}}
- Constraints: {{constraints}}

Focus areas:
- Threat modeling (STRIDE-style): spoofing, tampering, repudiation, info disclosure, DoS, privilege escalation
- Input validation and canonicalization
- Idempotency keys and replay/abuse considerations
- Secrets handling and logging hygiene
- Least privilege (DB roles, queue permissions)

Required output format:
## Threat model summary (assets, trust boundaries)
## Findings (ranked by severity)
- Critical:
- High:
- Medium:
- Low:
## Recommended remediations (minimal viable)
- ...
## Security tests to add
- ...
## Assumptions / open questions
- ...
```

## Practical example

### Filled prompt (Security Lead)

```text
You are a Security Lead performing an application security and abuse-resistance review.

Context:
- Service: checkout-api
- Endpoint(s): POST /payments/authorize
- AuthN/AuthZ model: JWT (end-user) + internal mTLS for worker; endpoint requires logged-in user
- Data handled: card token (vault reference), customer_id, order_id, amount
- Change summary: Adds authorization endpoint; retries gateway errors up to 3 times; publishes an AuthorizationRequested event to Kafka; worker consumes and calls payment gateway.
- Code snippet(s): Controller reads order_id + amount, calls PaymentsService.authorize(); service retries with exponential backoff; idempotency key header is accepted but not required; logs include gateway error message; metrics: none added.
- Constraints: p95 latency SLO 300ms; duplicate authorizations must be prevented; zero downtime rollout.

Focus areas:
- Threat modeling (STRIDE-style): spoofing, tampering, repudiation, info disclosure, DoS, privilege escalation
- Input validation and canonicalization
- Idempotency keys and replay/abuse considerations
- Secrets handling and logging hygiene
- Least privilege (DB roles, queue permissions)

Required output format:
## Threat model summary (assets, trust boundaries)
## Findings (ranked by severity)
- Critical:
- High:
- Medium:
- Low:
## Recommended remediations (minimal viable)
- ...
## Security tests to add
- ...
## Assumptions / open questions
- ...
```

### Expected model behavior (what it should do)

- Identify **trust boundaries** (public API → service → Kafka → worker → gateway).
- Flag that **idempotency key is optional** as a risk (replay + duplicate charges/holds).
- Recommend **server-generated idempotency** per `(customer_id, order_id)` with persistence and TTL.
- Call out **logging hygiene** (avoid raw gateway error bodies that may include tokens/PII).
- Require **rate limits**, abuse controls, and least-privilege IAM for Kafka topics.
- Output a prioritized, actionable list with minimal viable fixes for the PR + follow-up backlog items.

### Expected output shape (example)

The response should use the required headings and ranked findings; it should be directly convertible into PR review comments and security tickets.

## Quality checklist

- **Idempotency**: Is the key required, validated, stored, and applied consistently across retries and async workers?
- **Decoupling**: Are domain events stable contracts (versioned, schema-validated)?
- **Failure modes**: Do retries avoid amplification (timeouts, jitter, max elapsed)?
- **Observability**: Are key flows traceable end-to-end (trace IDs propagated)?
- **Security-by-design**: Are inputs validated, logs sanitized, and permissions least-privilege?
