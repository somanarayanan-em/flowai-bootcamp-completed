# 06 — Environments and Test Data

## Test environments

| Test use | Runtime / system under test | Isolation and configuration |
|----------|-----------------------------|-----------------------------|
| API CASEs | Flask 3.1.3 test client, Python 3.14.7, SQLite through `sqlite3` | Temporary file-backed SQLite database per test or fixture; client bound to that file |
| Persistence CASEs | Same Flask application and SQLite schema | Keep the temporary DB file across client/connection recreation; verify committed state from a newly opened connection |
| UI CASEs | React 19.3.0/Vite 8.3.0 on Node 22 LTS plus Flask API | Playwright Test 1.65.0; dedicated temporary `EMPLOYEE_DATABASE_PATH`; Vite and Flask origins configured as in local test run |

Version pins are governed by the [approved tech stack](../../solution-design-package/02-tech-stack.md). The QE phases define commands and fixture wiring. Do not point tests at a developer's normal database, shared state, or production data.

## Data strategy

- Use synthetic names only; employee names are personal information and no real employee data is needed to satisfy any CASE.
- Start each CASE from the smallest deterministic state that proves its Given condition. Use an empty store for empty-list cases; mixed Active/Inactive rows for list cases; known IDs and names for mutations; duplicate names only for duplicate cases.
- Create seed rows through the supported API or controlled test setup as appropriate. For the API operation under test, invoke that operation through the public route; for UI CASEs, perform the target action in the browser.
- Do not depend on sequential database IDs, specific list ordering, locale/collation behavior, or values not specified by requirements/design.
- Include invalid/missing/blank/status payloads only where a CASE defines them. Maximum name length and allowed character set are unresolved; do not test guessed limits.
- Clean up temporary DB and browser/server state after the run. A failed cleanup is a test-environment failure to report, not a passing product result.

## Data protection and access

NFR-7 requires organizational data-protection policy, but the policy and controls are not supplied in the source package. Synthetic data and isolated local stores reduce test exposure; they do not prove NFR-7. Record the policy/control evidence needed as an unresolved gap rather than claiming compliance.
