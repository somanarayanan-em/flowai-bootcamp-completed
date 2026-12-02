# 02 — Test Levels and Approach

## Test levels

| Level | Target | Approach |
|-------|--------|----------|
| API / service | Flask endpoints and SQLite behavior | pytest using an isolated temporary database and Flask test client |
| UI / workflow | React page integrated with Flask | Playwright against the Vite page and Flask API |

Vitest / Testing Library component tests are optional and are not required to close CASE IDs.

## Approach

- Requirements first: trace each scenario to FR, AC, BR, UI, and/or NFR identifiers.
- Use one CASE ID per Given/When/Then scenario.
- Treat the approved design as a check for additional testable behavior; label design-derived cases.
- Derive scripts only from approved scenarios, not by exploring the implementation to invent expected behavior.
- Keep each CASE ID assigned to one disposition and, when automated, one TEST phase.

See the sibling [functional scenarios](../scenarios/), [non-functional scenarios](../nfr-scenarios/), and [integration and edge scenario index](../integration-edge-scenarios.md).
