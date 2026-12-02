# 09 — Defect Management

## During execution

When actual behavior fails an approved CASE:

1. Preserve the failing run evidence and record the CASE ID, build/context, and observed result.
2. Add an entry to [bugs-and-issues-log.md](../../project-control/bugs-and-issues-log.md); do not fix the application at log time or during the QE run.
3. Link the defect to impacted requirement/design IDs and the phase where it was found. Include reproduction preconditions/steps and explicit expected versus actual behavior.
4. Record the CASE result as Fail; a defect entry does not itself prove or close the test.
5. Continue only with other independent CASEs that can still be run validly. Do not mask a blocked dependent CASE as pass.

## Classification and status

Use the shared project-control fields and allowed values: impact type (missed/new requirement or badly implemented requirement), location (backend, frontend, or both), severity (low/medium/high), status (new, to do, priority, hold, fixed), fixed date, and any linked bug-fix phase. Do not create alternate QE-only severity/status vocabularies.

Severity is chosen from the shared log's low/medium/high options. The source package does not define numeric thresholds, response SLAs, ownership rules, or automatic release-blocking severities; these remain owner decisions and must not be invented by QE.

## Fix verification and retest

The implementer remediates through the project workflow, outside the QE execution run. Once a candidate fix is available and the owner authorizes retest, rerun the failing CASE using its approved preconditions and record a new result linked to the defect. Mark the log entry fixed and set the fixed date only when the project-control convention is met. Retest does not erase the original failure history.

Any behavior change that exposes an ambiguous requirement must be handled through the requirements/change process, not resolved by editing the expected result ad hoc.
