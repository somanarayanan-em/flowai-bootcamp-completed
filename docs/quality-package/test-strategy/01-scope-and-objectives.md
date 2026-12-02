# 01 — Scope and Objectives

## Objective

Prove that the employee list capability meets the accepted requirements. Scenarios are derived from requirements first; approved solution design details are added as identified design deltas, not used to rewrite requirements.

## In scope

- FR-1 through FR-7, AC-1 through AC-12, BR-1 through BR-8, and UI-1 through UI-7
- NFR-4 (durability) and NFR-5 (concurrent writes do not corrupt a record)
- Design-introduced behaviors needed to test the defined API and UI

## Out of scope

- Delete, bulk import/export, search, sort, filter, paging, and undo
- In-app roles, sign-in, approvals, audit trail, or authorization grant
- Extra employee attributes; HR/payroll ID meaning; rehire policy
- Visual branding, and NFRs without measurable executable criteria

Open questions remain open and are tracked in the sibling [requirements and design gaps](../requirements-gaps.md). The [traceability matrix](../traceability-matrix.md) records waived coverage and its rationale.
