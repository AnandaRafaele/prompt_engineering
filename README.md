# Prompt Engineering for Software Engineering (SDLC Portfolio)

This repository is a technical portfolio that demonstrates **advanced Prompt Engineering techniques** applied to real-world **Software Engineering work across the SDLC** (requirements, design, implementation, testing, operations, documentation, governance).

## What you will find here

- **Reusable prompt boilerplates** with clear `{{placeholders}}`
- **Senior-level scenarios** (legacy refactors, distributed debugging, architecture decisions, security reviews)
- **Expected output shapes** (checklists, JSON, decision matrices) to keep results deterministic and reviewable
- **Quality gates** tied to engineering outcomes: **idempotency**, **observability**, **decoupling**, **failure modes**, **security-by-design**

## How to use

1. Pick an SDLC stage below.
2. Open a technique file and copy the **Boilerplate prompt** block.
3. Fill the `{{placeholders}}` with your project context.
4. Run it in your LLM of choice (ChatGPT, Claude, Gemini, local models) and compare the output to the **Expected output shape**.

## SDLC navigation

- [00 — Foundations](sdlc/00-foundations/README.md)
- [01 — Requirements & Design](sdlc/01-requirements-and-design/README.md)
- [02 — Implementation](sdlc/02-implementation/README.md)
- [03 — Testing & Quality](sdlc/03-testing-and-quality/README.md)
- [04 — Operations & Observability](sdlc/04-operations-and-observability/README.md)
- [05 — Documentation & Governance](sdlc/05-documentation-and-governance/README.md)

## Conventions

- **Placeholders**: `{{like_this}}` (required) and `{{optional:like_this}}` (optional, explicitly marked)
- **Output formats**: prompts ask for strict formats (markdown sections, JSON) to reduce ambiguity
- **Safety**: examples avoid secrets; never paste credentials into prompts

## Quick start (example placeholder fill)

If a prompt asks for:

- `{{service_name}}`: `billing-api`
- `{{stack}}`: `Node.js 20 + TypeScript + Postgres + Kubernetes`
- `{{constraints}}`: `SLO 99.9%, multi-region, read-after-write consistency for invoices`

Fill them exactly, run the prompt, and validate the output against the file’s **Quality checklist**.

---

See [STYLE_GUIDE.md](STYLE_GUIDE.md) for tone, formatting, and output-shape rules, and [CONTRIBUTING.md](CONTRIBUTING.md) if you want to extend this portfolio.
