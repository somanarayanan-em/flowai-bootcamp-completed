# 08 — Entry and Exit Criteria

## Package / plan entry

- Requirements and solution design are available as sources of truth.
- Scenario package, gaps, coverage, and dispositions have passed the package gate.
- The QE plan gate is approved before generating any CASE scripts.

## TEST phase entry

- The phase's prerequisites are complete and its status is not Blocked.
- The plan gate is approved.
- Only the CASE IDs listed in that TEST phase are in scope for the run.
- Test data and environment are isolated as described in the phase.

## TEST phase exit

- The phase's planned scripts have been reviewed and executed.
- Results are recorded per CASE ID.
- Failures are logged in the project-control defect log; the app is not fixed during the QE run.
- Any blocked or unexecuted CASE IDs are reported with their reason; do not imply a pass.

The [QE phase status](../qe-phase-status.md) and each phase's success criteria track execution state.
