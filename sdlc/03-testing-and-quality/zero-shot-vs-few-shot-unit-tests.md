# Zero-shot vs Few-shot (Unit Test Generation)

## Technique and objective

**Technique**: Compare a **zero-shot** prompt (no examples) against a **few-shot** prompt (includes a small set of high-quality exemplars) for the same task.

**Objective (why in dev)**: Improve alignment with project conventions (test structure, naming, mocks, fixtures, assertions) and reduce hallucinated APIs by providing **examples that encode “how we do it here”**.

## Context of use (user story)

You are a Senior Fullstack Engineer inheriting a TypeScript codebase with a flaky billing module. You need to rapidly add unit tests for a critical function before refactoring it. The project uses **Vitest** and has strict conventions for mocks and time control.

## Boilerplate prompt

### Zero-shot template

```text
You are a senior test engineer.

Task: Generate unit tests for the function below using {{test_framework}} in {{language}}.

Project context:
- Framework: {{test_framework}} (and assertion style)
- Runtime: {{runtime}}
- Module purpose: {{module_purpose}}
- Constraints: {{constraints}}

Code under test:
{{code_under_test}}

Required output format:
## Test plan (cases)
- ...
## Test code
```{{language}}
...tests...
```

Rules:
- Do not invent dependencies; only mock what the snippet shows.
- Make tests deterministic (no real time, no network).
- Cover edge cases and failure modes.
```

### Few-shot template (with exemplars)

```text
You are a senior test engineer. Follow the project’s testing conventions exactly.

Task: Generate unit tests for the function below using {{test_framework}} in {{language}}.

Project conventions (examples):
Example 1:
```ts
import { describe, it, expect, vi } from 'vitest';

describe('sum', () => {
  it('adds numbers', () => {
    expect(1 + 2).toBe(3);
  });
});
```

Example 2 (mocks + timers):
```ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';

describe('retry', () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());

  it('retries with backoff', async () => {
    const fn = vi.fn()
      .mockRejectedValueOnce(new Error('transient'))
      .mockResolvedValueOnce('ok');

    const p = retry(fn, { retries: 2, baseDelayMs: 100 });
    await vi.advanceTimersByTimeAsync(100);
    await expect(p).resolves.toBe('ok');
  });
});
```

Project context:
- Runtime: {{runtime}}
- Module purpose: {{module_purpose}}
- Constraints: {{constraints}}

Code under test:
{{code_under_test}}

Required output format:
## Test plan (cases)
- ...
## Test code
```{{language}}
...tests...
```

Rules:
- Match import style and naming from the examples.
- Do not invent dependencies; only mock what the snippet shows.
- Make tests deterministic (fake timers, controlled randomness).
```

## Practical example

### Code under test

```ts
export function computeInvoiceTotal(input: {
  items: Array<{ priceCents: number; quantity: number }>;
  discountPercent?: number;
  taxPercent: number;
}): number {
  if (input.taxPercent < 0) throw new Error('taxPercent must be >= 0');
  const subtotal = input.items.reduce((acc, it) => acc + it.priceCents * it.quantity, 0);
  const discount = input.discountPercent ? Math.floor(subtotal * (input.discountPercent / 100)) : 0;
  const taxed = Math.floor((subtotal - discount) * (1 + input.taxPercent / 100));
  return Math.max(0, taxed);
}
```

### Filled prompt (zero-shot)

```text
You are a senior test engineer.

Task: Generate unit tests for the function below using Vitest in TypeScript.

Project context:
- Framework: Vitest
- Runtime: Node.js 20
- Module purpose: Billing calculations for invoices
- Constraints: tests must be deterministic; follow Arrange/Act/Assert; avoid snapshot tests

Code under test:
<the computeInvoiceTotal function above>
```

### Filled prompt (few-shot)

```text
You are a senior test engineer. Follow the project’s testing conventions exactly.

Task: Generate unit tests for the function below using Vitest in TypeScript.

Project conventions (examples):
<the two exemplars above>

Project context:
- Runtime: Node.js 20
- Module purpose: Billing calculations for invoices
- Constraints: tests must be deterministic; follow Arrange/Act/Assert; avoid snapshot tests

Code under test:
<the computeInvoiceTotal function above>
```

### Expected model behavior (what it should do)

- Produce a **test plan** covering:
  - happy path with multiple items
  - discount handling (undefined vs 0 vs >0)
  - tax rounding behavior (floor)
  - validation (negative tax percent throws)
  - non-negative clamp (cannot go below 0)
- Generate Vitest tests that compile and run without invented imports.
- In few-shot mode, match the exemplar style (imports, `describe/it`, naming).

### Expected output shape

- A short bullet list under **Test plan (cases)**.
- A single TypeScript test file under **Test code** with deterministic assertions.

## Quality checklist

- **Determinism**: no real time, no network, no randomness.
- **Coverage**: covers failure modes and rounding edge cases.
- **Conventions**: imports and structure match the project’s examples (few-shot).
