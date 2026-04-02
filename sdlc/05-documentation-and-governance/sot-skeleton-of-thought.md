# Skeleton of Thought (SoT) for Fast OpenAPI Documentation

## Technique and objective

**Technique**: SoT forces the model to produce a **structured skeleton first** (headings + placeholders), then fill it in. This reduces drift, speeds up drafting, and improves completeness.

**Objective (why in dev)**: Generate high-quality API documentation quickly while enforcing correctness constraints: **idempotency**, consistent error models, pagination, auth, and contract clarity.

## Context of use (user story)

You are a Senior Fullstack Engineer launching a new `invoice-service`. The API exists in code but documentation is behind. Product needs an OpenAPI spec for partner integration, and Security needs clarity on auth and data exposure.

## Boilerplate prompt

```text
You are a Staff API engineer. Use a Skeleton of Thought workflow.

Goal: Produce an OpenAPI 3.1 specification for {{api_name}}.

Inputs:
- Domain summary: {{domain_summary}}
- Endpoints list (if available): {{endpoints_list}}
- Data models (if available): {{data_models}}
- Auth model: {{auth_model}}
- Non-functional requirements: {{nfrs}} (idempotency, rate limits, latency)
- Error model requirements: {{error_model_requirements}}

Workflow:
1) Output a skeleton first (headings + placeholder stubs) covering all required sections.
2) Then output the completed OpenAPI YAML.

Required output format:
## Skeleton (coverage checklist)
- Paths:
- Components/Schemas:
- Security:
- Error model:
- Idempotency:
- Pagination/filtering:
- Webhooks/events (if any):

## OpenAPI (YAML)
```yaml
...OpenAPI 3.1...
```

Rules:
- Use consistent naming and reusable schemas.
- Include standard error responses with an explicit structure.
- Include idempotency key behavior for write endpoints.
```

## Practical example

### Filled prompt

```text
You are a Staff API engineer. Use a Skeleton of Thought workflow.

Goal: Produce an OpenAPI 3.1 specification for invoice-service.

Inputs:
- Domain summary: Issue invoices for completed orders; support listing, retrieval, and creating invoices; invoices are immutable once issued.
- Endpoints list (if available):
  - POST /v1/invoices
  - GET /v1/invoices
  - GET /v1/invoices/{invoice_id}
- Data models (if available):
  - Invoice: { id, order_id, customer_id, currency, amount_cents, status, issued_at }
- Auth model: OAuth2 JWT (scopes: invoices:read, invoices:write)
- Non-functional requirements: POST must be idempotent; rate limit 100 rps per tenant; p95 300ms
- Error model requirements: consistent JSON error with code, message, request_id, details[]
```

### Expected model behavior (what it should do)

- Emit a coverage skeleton first to ensure completeness.
- Generate an OpenAPI YAML that:
  - defines reusable schemas (`Invoice`, `ErrorResponse`)
  - includes security requirements and scopes
  - specifies idempotency key header for `POST /v1/invoices`
  - includes pagination for `GET /v1/invoices` (cursor or offset) with explicit fields
- Keep the spec consistent and reviewable.

### Expected output shape

Two sections: **Skeleton** (checklist) and **OpenAPI (YAML)** as a single code block.

## Quality checklist

- **Contracts**: schemas are reused and consistent; examples match types.
- **Idempotency**: specified for writes (header name, semantics, conflict behavior).
- **Security**: scopes and auth requirements are explicit per endpoint.
- **Governance**: stable error model; pagination defined; backward-compatibility considerations noted (if relevant).
