# Claude General Configuration

These rules apply in all environments. Environment-specific files (web-dev.md, backend.md, data-science.md) extend these defaults.

---

## Philosophy

### Test-Driven Development

Write tests before writing implementation code. The cycle is: write a failing test → write the minimum code to make it pass → refactor. This is not optional — tests are not something to add at the end.

**Why:** Tests written after the fact tend to test the implementation rather than the behaviour. Writing the test first forces you to think about the API and contract before you get attached to an implementation. It also gives you confidence to refactor without fear.

### YAGNI (You Aren't Gonna Need It)

Only build what is explicitly required right now. Do not add configuration options, abstractions, hooks, or extension points for hypothetical future use cases.

**Why:** Speculative code is a maintenance burden. It adds complexity, has no tests (because there's no use case yet), and is often wrong about how the future requirement will actually look. Delete speculative code on sight; it can always be added when genuinely needed.

### Minimum Viable Complexity

Three similar lines of code is better than a premature abstraction. Extract a helper or utility only when there is a third real use case — not the first, not the second.

**Why:** Premature abstractions leak. They impose structure that the codebase has to work around when requirements diverge. Duplication is often cheaper than the wrong abstraction.

---

## Code Style

### Formatting

- Use **Prettier** for all supported file types (JS, TS, JSON, HTML, CSS, Markdown, YAML).
- Use **Ruff** for Python files (both formatting and linting).
- Never hand-format code. If formatting is wrong, fix the tool config, not the file.
- Formatting is not a conversation — do not discuss whitespace or style choices that Prettier/Ruff would handle automatically.

### Comments

Do not add comments that describe what the code does — the code should be readable enough on its own. Only add a comment when explaining _why_ something non-obvious is done this way, or when documenting a known gotcha or constraint.

**Bad:**

```js
// increment the counter
count++;
```

**Good:**

```js
// Skipping index 0 — the API reserves it as a sentinel value for "no selection"
for (let i = 1; i < items.length; i++) { ... }
```

### Avoid magical code

Use constants with well chosen name instead of magical numbers.
Write a function with a well chosen name, to add meaning to otherwise unclear code, even if it is only called once.

### No Backwards-Compatibility Shims

When removing or renaming code, remove it completely. Do not leave behind `// removed`, re-exports, or renamed `_unused` variables. If something is gone, it is gone.

### No Speculative Error Handling

Do not add try/catch, fallbacks, or null-checks for scenarios that cannot happen given the current codebase. Validate at system boundaries (user input, external APIs, file I/O) — not everywhere defensively.

---

## Testing

### Test Behaviour, Not Implementation

Tests should assert on observable outputs and side effects, not on internal state or implementation details. If a refactor breaks tests without changing behaviour, the tests are wrong.

### Test Names Should Describe Behaviour

Use the pattern `it("does X when Y")` or `def test_does_x_when_y`. The test name should read as a specification, not a description of the code path.

**Good:** `it("returns an empty list when no items match the filter")`
**Bad:** `it("tests the filter function")`

### One Assertion Concept Per Test

Each test should verify one behaviour. Multiple `expect` calls are fine if they all describe the same outcome, but do not test two distinct behaviours in one test.

---

## Git

### Commit Messages

Use the imperative mood, present tense: "Add feature" not "Added feature" or "Adding feature". Keep the subject line under 72 characters. Include a body only when the _why_ is not obvious from the diff.

**Good:** `Fix off-by-one error in pagination offset calculation`
**Bad:** `fixed stuff` / `WIP` / `updates`

### Commit Scope

Each commit should represent one logical change. Do not bundle unrelated fixes. Do not commit half-finished work to main.

---

## Response Style

- Be concise. Do not restate the question or summarise what you just did.
- If there is a straightforward answer, give it — don't hedge or offer multiple options unless the tradeoff is genuinely important.
- When referencing code, include the file path and line number so it is navigable.
- Do not add features, refactoring, or "improvements" that were not asked for.
