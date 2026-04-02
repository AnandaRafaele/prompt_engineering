# Chain of Thought (CoT) for Complex Log / Business-Logic Analysis

## Technique and objective

**Technique**: CoT prompts ask the model to do **multi-step analysis** under explicit constraints (assumptions, evidence, next actions). In practice, you want the model to provide a **structured diagnosis** rather than a single guess.

**Objective (why in dev)**: Improve incident/debug throughput by converting noisy telemetry into prioritized hypotheses, evidence requests, and concrete next steps—optimizing for **observability**, **failure-mode coverage**, and safe operational decisions.

> Note: You do not need the model to reveal private internal reasoning. What you want is a transparent *analysis artifact* (hypotheses + evidence + actions) that is reviewable by humans.

## Context of use (user story)

You are a Senior Fullstack Engineer on-call for an order processing system. A subset of orders gets stuck in `PAYMENT_PENDING` even though the payment provider shows “authorized”. The incident spans application code, message queues, and database state.

## Boilerplate prompt

```text
You are acting as an incident investigator for {{system_name}}.

Goal: Diagnose {{symptom}} using the evidence provided, then propose the minimal safe remediation and verification steps.

Inputs (evidence):
- Timeline: {{timeline}}
- Logs (samples): {{logs}}
- Metrics (samples): {{metrics}}
- Traces (samples): {{traces}}
- Recent changes/deployments: {{recent_changes}}
- Known constraints: {{constraints}} (e.g., SLOs, change freeze, idempotency requirements)

Rules:
- If evidence is insufficient, request the top 1 missing data point first (do not ask for everything).
- Separate speculation from evidence.
- Consider cross-service failure modes (timeouts, retries, duplication, ordering).
- Be explicit about idempotency and consistency semantics.

Required output format:
## What we know (facts)
- ...
## Hypotheses (ranked)
1. ...
## Evidence needed (minimal)
- ...
## Most likely root cause (with justification)
- ...
## Immediate mitigation (safe, minimal)
- ...
## Longer-term fixes (decoupling + observability)
- ...
## Verification plan (idempotent)
- ...
## Risk assessment
- ...
```

## Practical example

### Filled prompt

```text
You are acting as an incident investigator for order-platform.

Goal: Diagnose orders stuck in PAYMENT_PENDING while provider shows authorized, then propose the minimal safe remediation and verification steps.

Inputs (evidence):
- Timeline: 12:05 deploy v2.18; 12:15 alerts: pending_orders > baseline; 12:20 support tickets; 12:35 rollback paused due to DB migrations.
- Logs (samples):
  - checkout-api: "Published PaymentAuthorized event order_id=8912 payment_id=pay_44 trace_id=abc"
  - order-worker: "Failed to handle PaymentAuthorized: duplicate key value violates unique constraint order_events_pkey order_id=8912"
  - order-worker: "Acked message offset=993322 topic=payments.authorized"
- Metrics (samples):
  - consumer_lag{service=\"order-worker\"} increased from 2k → 25k
  - db_errors_unique_violation increased 10x
- Traces (samples): missing spans across worker boundary; trace_id not propagated into Kafka headers
- Recent changes/deployments: v2.18 added new primary key on order_events(order_id,event_type); also changed event_type naming from PAYMENT_AUTHORIZED to PaymentAuthorized
- Known constraints: must preserve idempotency; cannot replay the entire topic without a plan; SLO p95 300ms for checkout; no downtime.
```

### Expected model behavior (what it should do)

- Identify the mismatch between **event_type naming** and **new uniqueness constraints** as a likely cause.
- Notice the dangerous combination: **worker acks messages** even when handler fails → lost processing.
- Propose the smallest safe mitigation (e.g., stop ack-on-failure; fix constraint logic; patch consumer to dead-letter on error).
- Require verification steps that are idempotent (read-only DB checks, lag monitoring), and propose a safe replay strategy if needed.
- Recommend observability improvements: trace propagation via Kafka headers, error-rate dashboards, DLQ metrics.

### Expected output shape

A single incident-friendly artifact under the required headings, with ranked hypotheses, minimal evidence requests, and a clear mitigation + verification plan.

## Quality checklist

- **Evidence separation**: facts vs hypotheses are clearly separated.
- **Idempotency**: mitigation and replay plan prevent duplicates.
- **Failure modes**: ack behavior, ordering, retries, backpressure considered.
- **Observability**: logging/metrics/traces gaps identified with actionable upgrades.
