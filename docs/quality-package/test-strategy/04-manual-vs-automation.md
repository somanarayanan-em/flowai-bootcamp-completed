# 04 — Manual vs. Automation

## Disposition model

Each CASE ID is assigned one disposition in [dispositions.md](../dispositions.md):

- **Automate (API):** pytest against Flask and SQLite.
- **Automate (UI):** Playwright against the React page integrated with Flask.
- **Out of scope:** no execution commitment for this release; the reason is recorded.

The current package has 36 Automate (API) CASE IDs and 12 Automate (UI) CASE IDs. It has no manual-only CASE IDs. Product topics outside scope and waived NFRs are documented separately; they are not counted as passed manual tests.

## What is automated

- API response and state behavior for list, create, edit, activate/deactivate, validation, unknown IDs, duplicate names, and no-role-header access.
- File-backed persistence and the defined sequential-overlapping-write checks.
- UI observables that cannot be established at the API level: single-page presentation, empty state with create available, selection and selection gating, create/edit form affordances, and visible outcome feedback.

The exact CASE-to-TEST phase mapping is in the [test phase plan](../test-phase-plan.md); automation scope must not be inferred from this summary.

## Human activities are gates, not substitute manual coverage

Humans approve the package and plan gates, review scripts against approved scenarios before execution, and review phase human-verification criteria. These activities do not count as executed CASE IDs unless a scenario is explicitly assigned a Manual disposition with an evidence-recording method.

No separate exploratory, compatibility, accessibility, visual-regression, or manual acceptance suite is currently authorized. Do not imply those activities occurred. If required, define their scope, environment, CASE IDs, evidence, and disposition before execution.

## Deferred / optional

Vitest / Testing Library component tests are optional and are not required for CASE closure. Browser automation is Playwright per the current approved design delta (CHG-001). Scripts are not generated or run until the [QE plan gate](../qe-plan-gate-notes.md) is approved.
