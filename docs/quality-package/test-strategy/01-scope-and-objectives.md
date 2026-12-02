# 01 — Scope and Objectives

## Objective

Provide evidence that Employee List Maintenance meets its approved functional and testable non-functional requirements, its acceptance criteria, and the observable behavior in the approved design. Testing must establish both the returned result and the resulting persisted/listed state where the requirement concerns a change.

The source hierarchy is:

1. Approved [requirements package](../../requirements-package/) defines required behavior.
2. Approved [solution design package](../../solution-design-package/) defines the implementation contract and identifies additional testable details.
3. This QE package translates those sources into scenarios, dispositions, and an execution plan. It does not redefine either source.

Design-only behavior is tagged as a design delta in its scenario and catalogued in the [integration and edge scenario index](../integration-edge-scenarios.md).

## In-scope product behavior

- Display every employee, including Inactive rows; show ID, first name, last name, and status; show a meaningful empty state while keeping create available.
- Select a row in the page and apply edit or status operations to that selected employee.
- Create with required names, system-assigned ID, Active default, and duplicate-name support.
- Edit first name and/or last name without changing status.
- Activate and deactivate without changing names; repeated status changes succeed; deactivated rows remain visible and selectable.
- Provide visible success or failure feedback for actions.
- Make all maintenance functions available to any user who can reach the tool; authorization grant is external.
- Prove saved changes persist and writes do not corrupt records or silently lose saved changes.

These behaviors trace to FR-1–FR-7, AC-1–AC-12, BR-1–BR-8, UI-1–UI-7, NFR-4–NFR-6. The [traceability matrix](../traceability-matrix.md) is the coverage record.

## Explicit exclusions and unresolved quality obligations

Delete, bulk import/export, search, sort, filter, paging, undo, in-app identity/roles, approvals, audit trail, extra employee attributes, rehire policy, visual branding, and authorization grant are not tested as features in this release.

NFR-1, NFR-2, NFR-3, NFR-7, and NFR-8 are not proven by current executable CASE IDs. This is not evidence that they are satisfied: usability and data-protection policy lack an agreed evaluation protocol; “hundreds,” “a few seconds,” and “normal business hours” lack measurable thresholds or operational criteria. Their gaps remain visible in [requirements and design gaps](../../requirements-package/10-assumptions-open-questions.md) and the [QE gaps log](../requirements-gaps.md). Do not silently convert these obligations into passes.

## Scope control

Every automated or manual CASE must trace to an approved requirement or be explicitly identified as a design delta. A proposed test that needs an unresolved product decision is recorded as a gap; it is not answered by choosing expected behavior. Any change to scope, expected behavior, or a CASE disposition must be reflected in the relevant source document and QE artifacts before execution.
