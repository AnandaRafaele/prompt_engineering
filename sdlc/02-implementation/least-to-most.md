# Least-to-most (Monolith → Microfrontends Migration Decomposition)

## Technique and objective

**Technique**: Least-to-most prompting decomposes a hard, end-to-end goal into an ordered set of smaller subproblems, starting with the least complex/highest leverage steps and progressing toward the hardest parts.

**Objective (why in dev)**: Produce an incremental migration plan that minimizes risk, preserves **idempotency** and **observability**, and improves **decoupling** without requiring a “big bang” rewrite.

## Context of use (user story)

You are a Senior Fullstack Engineer migrating a legacy React monolith (single SPA) into **microfrontends** owned by different teams. The monolith has shared state, inconsistent routing, and a fragile release process. You must ship continuously, keep p95 latency stable, and avoid breaking auth flows.

## Boilerplate prompt

```text
You are a Staff engineer designing an incremental migration using least-to-most decomposition.

Goal: Migrate {{current_system}} to {{target_architecture}} with minimal risk and continuous delivery.

Context:
- Current frontend: {{current_frontend_stack}}
- Backend/API: {{backend_context}}
- Deployment: {{deployment_context}}
- Team topology: {{teams}}
- Constraints: {{constraints}} (SLO, release cadence, compliance)

Requirements:
- Keep user-facing flows stable (no breaking routes, auth, payments).
- Preserve observability (frontend telemetry, tracing correlation IDs where applicable).
- Define rollback paths for each milestone.

Required output format:
## Current state (assumptions)
- ...
## Target state (definition)
- ...
## Decomposition (least → most)
### Milestone 1 — {{name}}
- Scope:
- Why this is low-risk:
- Deliverables:
- Rollback:
- Success metrics:

...repeat...

## Cross-cutting concerns
- Routing:
- Shared state:
- Design system / components:
- Auth/session:
- CI/CD:
- Observability:

## Risks and mitigations
- ...
```

## Practical example

### Filled prompt

```text
You are a Staff engineer designing an incremental migration using least-to-most decomposition.

Goal: Migrate a React monolith SPA to microfrontends (Module Federation) with minimal risk and continuous delivery.

Context:
- Current frontend: React 18 + Redux + React Router; single bundle; shared UI components mixed with business logic
- Backend/API: GraphQL gateway + some REST; auth via OAuth2 + cookies
- Deployment: Kubernetes + CDN; canary releases available
- Team topology: 3 teams (Checkout, Accounts, Catalog)
- Constraints: p95 LCP must not regress; SLO 99.9%; avoid breaking checkout; must keep error monitoring and session integrity
```

### Expected model behavior (what it should do)

- Start with foundational steps (telemetry baselines, route boundaries, shared design system extraction) before migrating business-critical pages.
- Define milestones that are independently shippable and reversible.
- Address tricky areas explicitly: shared state boundaries, auth/session propagation, routing ownership, version skew, and CI/CD.
- Provide measurable success criteria (performance budgets, error rate, bundle size, deployment frequency).

### Expected output shape

A milestone plan ordered least-to-most, with each milestone including rollback and success metrics.

## Quality checklist

- **Decoupling**: ownership boundaries are clear; shared libraries are minimized and versioned.
- **Observability**: telemetry is preserved across host/remotes; error budgets tracked.
- **Operability**: rollbacks are explicit; canary strategy defined.
- **Safety**: critical flows (auth/checkout) are migrated late with extra guardrails.
