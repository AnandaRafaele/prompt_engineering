# Style Guide — Prompt Engineering Portfolio

This guide defines the consistency rules for every technique file in this repository.

## Tone and vocabulary (software engineering)

Write in a **professional, technical, efficiency-focused** style.

Prefer concrete engineering terms such as:
- **idempotency**, **eventual consistency**, **read-after-write**
- **observability** (logs, metrics, traces), **SLO/SLA**, **error budgets**
- **decoupling**, **bounded contexts**, **contract testing**
- **threat modeling**, **least privilege**, **secure defaults**
- **failure modes**, **backpressure**, **timeouts**, **retries**, **circuit breakers**

Avoid marketing language and vague claims.

## Placeholder conventions

- Use `{{placeholders}}` for variables.
- Use descriptive names (snake_case): `{{service_name}}`, `{{framework}}`, `{{test_framework}}`.
- If optional, mark it explicitly: `{{optional:deployment_region}}`.

## Output-shape discipline (determinism)

Every boilerplate prompt must:
- Specify a strict output format (markdown headings and/or JSON).
- Request explicit assumptions when inputs are incomplete.
- Require trade-off discussion when multiple valid answers exist.

Recommended patterns:
- **Checklists** for reviews
- **Decision matrices** for architecture choices
- **Stepwise runbooks** for incident/debug flows
- **JSON** for structured artifacts (schemas, test cases)

## Safety and privacy

- Never include secrets in examples.
- When a prompt needs sensitive data, instruct the user to provide **redacted** values.
- For tool-augmented prompts (ReAct), include guardrails:
  - Confirm destructive actions
  - Prefer read-only commands first
  - Log what was executed and why

## File structure template (mandatory)

Every technique file must contain these sections, in this order:

1. **Technique and objective**
2. **Context of use (user story)**
3. **Boilerplate prompt** (with `{{placeholders}}`)
4. **Practical example** (filled prompt + expected model behavior/output shape)
5. **Quality checklist**
