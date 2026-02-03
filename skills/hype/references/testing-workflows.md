# Testing Workflows

## Test Naming

Use descriptive names that encode the scenario:

```
test_<function>_<scenario>_<expected_result>
```

Examples:
- `test_parse_empty_input_returns_error`
- `test_add_user_duplicate_email_throws`
- `test_calculate_total_with_discount_applies_correctly`

## Test Structure: Arrange-Act-Assert

Every test follows three steps:

1. **Arrange** — set up test data, preconditions, mocks
2. **Act** — call the function under test
3. **Assert** — verify the result

## Coverage Requirements per Task

For each completed task, tests must cover at minimum:

| Category   | Description                              | Required        |
|------------|------------------------------------------|-----------------|
| Happy path | Normal expected input and behavior       | Yes             |
| Edge case  | Boundary values, empty input, zero, max  | Yes             |
| Error case | Invalid input, missing data, exceptions  | Yes             |
| Regression | Bug fix must include a reproducing test  | If applicable   |

## When to Create vs. Update Tests

| Situation                     | Action                                       |
|-------------------------------|----------------------------------------------|
| New function or module        | Create new test file or test block            |
| Modified existing behavior    | Update existing tests to match new behavior   |
| Bug fix                       | Add regression test that fails without the fix|
| Refactor (no behavior change) | Existing tests must still pass as-is          |

## Pre-Completion Checklist

Before marking any task `[x]` in .hype/TODO.md:

1. ✅ All **new** tests pass
2. ✅ All **existing** tests still pass (no regressions)
3. ✅ Test output is clean — no unexpected warnings or skipped tests
4. ✅ Tests are deterministic — no flaky or order-dependent behavior

## Test Failure Protocol

When tests fail:

1. Read the failure message carefully
2. Determine root cause: implementation bug vs. incorrect test expectation
3. Fix the source of the error
4. Re-run the **full** test suite (not just the failing test)
5. Only proceed when all tests are green