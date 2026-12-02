# 06 — Environments and Test Data

## Environments

- API tests use the Flask test client and a temporary SQLite file.
- UI tests use the Vite React page integrated with Flask and a dedicated temporary SQLite database.
- Test dependencies and runtime versions follow the approved [solution tech stack](../../solution-design-package/02-tech-stack.md).
- Do not use a shared or production database for QE test data.

## Data

Use synthetic employee records. Set up only the rows needed by each CASE ID, including mixed Active/Inactive records, empty stores, duplicates, and invalid input where specified. Keep each run isolated and deterministic; do not assert list ordering because it is unspecified.
