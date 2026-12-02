# QE Phase Status

Progress tracker for QE TEST phases. **This file is the source of truth for status.** The eight-section contract for each phase is linked from **Phase ID** in the [test phase plan](test-phase-plan.md).

## Agent pickup

1. Confirm the [plan gate](qe-plan-gate-notes.md) is approved before generating any script.
2. Read this table top to bottom (dependency order).
3. The next phase to execute is the first row whose Status is **Not Started** (skip **Completed**; stop if **Blocked** unless the user asks to work the blocker).
4. Open that row’s **Phase ID** link in the QE plan. Execute only that phase’s Identity, Goal, Dependencies, Plan, Outcome, and gates. Do not implement later TEST phases in the same pass.
5. Scripts come from the CASE IDs listed in that phase only — not from reading application code.
6. When status changes, update **Status**, **Completion date**, and **Blockers** on that row.
7. Log defects in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md). Log only; do not fix the app during the run.


| Phase ID | Phase Name | Status | Completion date | Blockers |
| -------- | ---------- | ------ | --------------- | -------- |
| [TEST-001](test-phase-plan.md#test-001) | QE Scaffolding | Not Started | | |
| [TEST-002](test-phase-plan.md#test-002) | List Employees API | Not Started | | |
| [TEST-003](test-phase-plan.md#test-003) | Create Employee API | Not Started | | |
| [TEST-004](test-phase-plan.md#test-004) | Edit Employee API | Not Started | | |
| [TEST-005](test-phase-plan.md#test-005) | Activate / Deactivate API | Not Started | | |
| [TEST-006](test-phase-plan.md#test-006) | Persistence and Concurrency | Not Started | | |
| [TEST-007](test-phase-plan.md#test-007) | Playwright UI Verification | Not Started | | |


Status values: Not Started, In Progress, Completed, Blocked.

Index: [test-phase-plan.md](test-phase-plan.md). Next phase (from this table): TEST-001 (after plan gate). Execution continues on `quality-execution`.
