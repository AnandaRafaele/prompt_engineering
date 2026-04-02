# Tree of Thoughts (ToT) for Architecture Decisions (Saga vs TCC)

## Technique and objective

**Technique**: ToT explores multiple candidate solutions (“branches”), evaluates them against explicit criteria, and converges on a decision with a transparent rationale.

**Objective (why in dev)**: Avoid premature convergence when several designs are plausible. ToT produces a decision artifact that can be reviewed in an ADR: trade-offs around **consistency**, **latency**, **coupling**, **operability**, and failure recovery.

## Context of use (user story)

You are a Senior Fullstack Engineer designing a transaction workflow for an e-commerce platform. The workflow spans multiple services (`orders`, `inventory`, `payments`, `shipping`). You must choose between:
- **Saga Pattern** (orchestration or choreography)
- **TCC (Try-Confirm/Cancel)**

Constraints:
- Payment authorization must be idempotent.
- Inventory reservation must be time-bound.
- Operational burden must be manageable (on-call load, observability).

## Boilerplate prompt

```text
You are a principal software architect facilitating a design decision using Tree of Thoughts.

Decision to make: {{decision_statement}} (e.g., "Saga vs TCC for order fulfillment").

Context:
- Domain: {{domain_context}}
- Services involved: {{services}}
- Current architecture: {{current_architecture}}
- Consistency requirements: {{consistency_requirements}}
- Latency/SLO: {{slo}}
- Failure modes observed/expected: {{failure_modes}}
- Operational constraints: {{operational_constraints}}

Generate 3-5 candidate branches. For each branch:
- Describe the approach at a high level (no code needed unless necessary).
- Evaluate with the rubric below.
- Identify failure recovery strategies and observability requirements.

Rubric (score 1-5 with justification):
- Data consistency and correctness
- Idempotency and deduplication strategy
- Latency and user experience
- Coupling / decoupling between services
- Complexity and operability (runbooks, on-call)
- Testing strategy (contract, integration)
- Rollback/compensation complexity

Required output format:
## Branches
### Branch 1 — {{branch_name}}
- Description:
- Scoring (rubric):
- Failure recovery:
- Observability:
- Risks:

...repeat...

## Recommendation
- Chosen branch:
- Why (top 3 reasons):
- Key assumptions:
- Non-goals:

## Implementation notes (high level)
- Message contracts / APIs:
- Idempotency keys:
- State machine:
- Testing plan:
```

## Practical example

### Filled prompt

```text
You are a principal software architect facilitating a design decision using Tree of Thoughts.

Decision to make: Saga vs TCC for order fulfillment.

Context:
- Domain: E-commerce checkout and fulfillment
- Services involved: orders, inventory, payments, shipping
- Current architecture: event-driven with Kafka; services own their DBs; no distributed transactions
- Consistency requirements: orders must not ship without payment; inventory cannot be oversold; allow eventual consistency for non-critical projections
- Latency/SLO: checkout p95 300ms; background fulfillment can be async
- Failure modes observed/expected: consumer lag spikes; occasional duplicated events; payment provider timeouts
- Operational constraints: small SRE team; need strong observability; minimize manual compensations
```

### Expected model behavior (what it should do)

- Propose meaningful branches (e.g., Saga-orchestrated, Saga-choreographed, TCC with reservation semantics, hybrid with outbox + orchestrator).
- Score consistently and explicitly justify trade-offs.
- Highlight **idempotency** and deduplication as first-class concerns (outbox/inbox, idempotency keys, exactly-once illusions).
- Include operability requirements: tracing across boundaries, DLQ strategy, dashboards, runbooks.
- Converge to a recommendation with clear assumptions and a test plan.

### Expected output shape

A structured ADR-like artifact with branches, rubric scoring, and a single recommendation.

## Quality checklist

- **Decision transparency**: multiple branches evaluated, not just one answer.
- **Consistency semantics**: explicit (strong vs eventual) per workflow step.
- **Operability**: runbooks, alerting, DLQ/backlog handling included.
- **Decoupling**: avoids tight coupling without sacrificing correctness.
