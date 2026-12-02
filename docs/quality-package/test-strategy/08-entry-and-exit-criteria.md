# 08 — Entry and Exit Criteria

## Package readiness

The test package is ready for its gate when:

- Requirement and design sources are identified and the case set is derived from those sources.
- Every CASE has a unique ID, Given/When/Then, source trace, and type.
- In-scope FR/AC case-type coverage or a specific not-applicable/waiver rationale is recorded in the [traceability matrix](../traceability-matrix.md).
- Every CASE has one disposition and each waiver/gap is visible in [dispositions](../dispositions.md) and the [gaps log](../requirements-gaps.md).
- Scenario definitions are not contradicted by the approved requirements; design deltas are explicitly labeled.

## QE plan / script-generation gate

The [test phase plan gate](../qe-plan-gate-notes.md) must be approved before generating scripts. The plan must map each automated CASE ID to exactly one TEST phase, identify dependencies and the intended harness/environment, and state phase verification and evidence requirements. The recorded gate approval is the execution authority; a draft strategy is not itself approval.

## TEST phase entry

Before a TEST phase starts:

- Its status is Not Started or In Progress, it is not Blocked, and required predecessor phases are complete per [qe-phase-status.md](../qe-phase-status.md).
- The plan gate remains approved and the active phase's CASE list is the scope boundary.
- The target build and pinned runtime/tool dependencies are available.
- A temporary database and deterministic data setup are available; UI phase has its configured browser/server setup.
- Each script has been reviewed against the approved scenario before its first run.

If a prerequisite, build, environment, or test data setup fails, mark or report the phase as blocked; do not report CASEs as passed.

## CASE and phase exit

A CASE exits as **Pass** only when all required Given/When/Then outcomes are observed and recorded. It exits as **Fail** when actual behavior contradicts the expected outcome, with a defect logged where appropriate. It exits as **Blocked/Not run** when a prerequisite prevents a valid execution; never count it as pass.

A TEST phase is complete only when:

- All CASE IDs assigned to it have a recorded result, or explicitly remain blocked/not run with reason and disposition.
- The phase's automated and human verification gates have been completed or exceptions are documented and approved.
- Defects are logged in the project-control log and execution results are recorded per CASE ID in the QE execution repository.
- Phase status and completion metadata are updated in [qe-phase-status.md](../qe-phase-status.md).

Passing the planned CASE set demonstrates only the stated coverage. It does not close waived NFRs, unresolved requirements questions, or out-of-scope features.
