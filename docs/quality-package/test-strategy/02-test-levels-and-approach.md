# 02 — Test Levels and Approach

## Levels and targets

| Level | Target and boundary | Required approach | Evidence |
|-------|--------------------|-------------------|----------|
| API / persistence integration | Flask routes operating on the real SQLite schema and temporary database | pytest Flask test client; exercise public HTTP routes and inspect response and resulting list/store state | CASE result, request, status/body assertions; persistence checks use a new client/connection to the same file |
| Browser workflow | React single-page UI integrated with Flask and isolated SQLite | Playwright through the user-visible page; use the API only for deterministic setup where necessary, not to replace the UI action under test | CASE result and observable page state; verify selected target, action result, and refreshed list where specified |

These levels correspond to [TEST-002–TEST-006](../test-phase-plan.md) for API/persistence and [TEST-007](../test-phase-plan.md) for UI. [TEST-001](../test-phase-plan.md) creates the QE harness and is not product-behavior coverage.

## Execution approach

1. Establish reusable test scaffolding with a temporary file-backed SQLite store and Flask test client. Do not use an in-memory substitute for durability tests.
2. Execute API cases against the same Flask routes and payload contracts defined in the approved API design. Assert status, JSON shape, field values, and no-write conditions.
3. Execute persistence cases against a committed file-backed store, opening a new client/connection to verify the result survives the operation boundary.
4. Execute UI cases against the running React page and Flask API. Assert user-observable behavior; do not make visual-branding assertions or introduce extra routes/features.
5. Keep setup/teardown deterministic and isolated by CASE/run. Any backend seed/setup is not a substitute for the user action whose behavior the CASE tests.
6. Generate scripts only from approved scenarios and CASE IDs after the plan gate. Review the script against Given/When/Then before running it; do not mine implementation code to invent expected behavior.

## Assertion principles

- Assert only specified behavior: do not assert list order, unspecified error wording, maximum name length/character set, or unsupported failure recovery.
- For a rejected write, verify both the failure response and unchanged state when the scenario requires no persistence.
- For successful writes, verify the expected object/state and persistence where applicable.
- For UI behavior, assert visible state and action targeting, not implementation details such as component structure or CSS class names unless needed as stable selectors.
- A CASE passes only when its scenario's complete Then outcome is demonstrated; partial assertions do not close it.

## Tool boundary

pytest 9.1.1 and Playwright Test 1.65.0 are the planned automation tools; Python 3.14.7, Flask 3.1.3, Node 22 LTS, React 19.3.0, Vite 8.3.0, and SQLite via Python `sqlite3` are pinned in the [approved tech stack](../../solution-design-package/02-tech-stack.md). Vitest / Testing Library is optional and is not an alternate required path for closing the approved UI CASE IDs.
