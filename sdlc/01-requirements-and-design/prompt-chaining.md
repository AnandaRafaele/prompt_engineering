# Prompt Chaining (Requirement → Sequence Diagram → DB Schema → Boilerplate Code)

## Technique and objective

**Technique**: Prompt chaining splits one complex request into a **sequence of prompts** where each step produces an artifact that becomes the next step’s input.

**Objective (why in dev)**: Reduce inconsistency and hallucination by enforcing **explicit handoffs** between artifacts (requirements → interaction design → data model → implementation scaffolding), improving **decoupling**, contract clarity, and reviewability.

## Context of use (user story)

You are a Senior Fullstack Engineer building a new “Refunds” capability across services. Product requirements are ambiguous and stakeholders disagree about edge cases (partial refunds, duplicate requests, timeouts). You need a workflow that produces:
- a clear sequence diagram of interactions
- a database schema (including idempotency + outbox/inbox patterns)
- boilerplate code skeletons (handlers, repositories, DTOs)

## Boilerplate prompt

Below is a 4-step chain. Run each step separately and paste outputs forward.

### Step 1 — Normalize requirements (functional + non-functional)

```text
You are a Staff Product+Engineering Analyst.

Goal: Turn the following input into an unambiguous engineering requirement spec.

Input requirement (raw):
{{raw_requirement}}

Context:
- System: {{system_context}}
- Constraints: {{constraints}} (SLOs, compliance, migration limits)

Required output format:
## Functional requirements
- ...
## Non-functional requirements
- Idempotency:
- Consistency:
- Observability:
- Security:
## Edge cases
- ...
## Open questions (max 5)
- ...
```

### Step 2 — Produce a sequence diagram (Mermaid)

```text
You are a principal engineer.

Goal: Create a sequence diagram for the workflow using Mermaid.

Inputs:
- Requirements spec: {{requirements_spec_from_step_1}}
- Services involved: {{services}}

Rules:
- Use explicit idempotency behavior on write operations.
- Include failure paths (timeouts, retries, compensations).

Required output format:
```mermaid
sequenceDiagram
  ...diagram...
```
```

### Step 3 — Derive DB schema (and event contracts)

```text
You are a Staff backend engineer.

Goal: Propose a DB schema and event contracts to support the workflow.

Inputs:
- Requirements spec: {{requirements_spec_from_step_1}}
- Sequence diagram: {{sequence_diagram_from_step_2}}
- Database: {{database}} (e.g., Postgres)

Rules:
- Include idempotency storage (keys, TTL, uniqueness).
- Include outbox/inbox strategy where relevant.
- Optimize for operability (auditability, backfills, replays).

Required output format:
## Tables (DDL)
```sql
...DDL...
```
## Event contracts
```json
...event examples...
```
## Indexes and constraints
- ...
```

### Step 4 — Generate boilerplate code skeleton

```text
You are a Staff fullstack engineer.

Goal: Generate boilerplate code skeletons based on the artifacts.

Inputs:
- Requirements: {{requirements_spec_from_step_1}}
- Diagram: {{sequence_diagram_from_step_2}}
- Schema/contracts: {{db_schema_and_events_from_step_3}}
- Stack: {{stack}} (language, framework)

Rules:
- Do not generate complete production code; generate scaffolding with clear TODOs.
- Enforce idempotency and consistent error handling boundaries.
- Include observability hooks (structured logs, metrics, trace propagation points).

Required output format:
## File tree
```text
...files...
```
## Key files (skeletons)
### {{file_1_path}}
```{{language}}
...skeleton...
```
...repeat...
```

## Practical example

### Filled chain (high-level)

**Step 1 input**:
- `{{raw_requirement}}`: "Add refunds. If payment fails, try again. Avoid duplicates. Partners need an API."
- `{{system_context}}`: "Event-driven services: orders, payments, ledger. Postgres per service. Kafka."
- `{{constraints}}`: "SLO 99.9%, refund operations must be idempotent, audit logs required."

**Expected model behavior across the chain**

- Step 1 clarifies requirements + edge cases and produces explicit NFRs (idempotency keys, observability requirements).
- Step 2 outputs a Mermaid sequence diagram including failure paths and retry boundaries.
- Step 3 outputs DDL with constraints for idempotency and an outbox table for publishing events.
- Step 4 outputs a file tree and code skeletons wired to the contracts, not random APIs.

### Expected output shape

Four artifacts, each in the exact output format for its step, suitable for review in PR/ADR.

## Quality checklist

- **Handoffs**: each step’s output is directly consumable by the next step without reinterpretation.
- **Idempotency**: explicitly modeled in both API and DB schema.
- **Decoupling**: events/contracts are versionable and avoid leaking internal DB shapes.
- **Observability**: includes correlation IDs, structured logs, and key metrics for SLO tracking.
