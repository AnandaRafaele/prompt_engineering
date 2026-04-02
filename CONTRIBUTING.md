# Contributing

This repository is a documentation-first portfolio. Contributions should preserve consistency, determinism, and software-engineering relevance.

## Adding a new technique file

1. Choose the SDLC stage folder under `sdlc/`.
2. Create a new `*.md` file with a clear, kebab-case name.
3. Follow the mandatory structure from [STYLE_GUIDE.md](STYLE_GUIDE.md).
4. Add a link to the SDLC stage index (`sdlc/<stage>/README.md`).
5. Update root [README.md](README.md) only if you add a new SDLC stage (rare).

## Naming conventions

- **Folders**: `sdlc/<nn>-<stage-name>/`
- **Technique files**: `kebab-case.md`
- **Placeholders**: `{{snake_case}}` (optional placeholders use the prefix `optional:`)

## Prompt quality rules

- Require a strict output shape (markdown sections and/or JSON).
- Request explicit assumptions when context is missing.
- Prefer operationally useful artifacts: checklists, rubrics, runbooks, schemas.
- Include guardrails for destructive actions and sensitive data.

## Example snippet (placeholders)

```text
You are acting as {{role}}.

Context:
- Service: {{service_name}}
- Stack: {{stack}}
- Constraints: {{constraints}}
```
