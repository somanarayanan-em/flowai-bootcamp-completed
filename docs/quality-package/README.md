# Quality Package — Employee List Maintenance

**Status:** Pass 1 + Pass 2 complete; Pass 3 QE plan drafted — ready for plan gate (pre–Pass 4)  
**Branch context:** `quality-package`  
**Source of truth for scenarios:** [requirements package](../requirements-package/), then design delta from [solution design package](../solution-design-package/)

This package holds the QE test package and QE plan for the employee list capability. Scenarios come from requirements first. Scripts are generated only after the [plan gate](qe-plan-gate-notes.md) is approved.

## How to read this package

1. Start with [test-strategy/](test-strategy/) for strategy topics.
2. Open functional [test scenarios](scenarios/) by area.
3. Check [requirements and design gaps](requirements-gaps.md), the [traceability matrix](traceability-matrix.md), [non-functional scenarios](nfr-scenarios/), and [integration and edge scenarios](integration-edge-scenarios.md).
4. Review [dispositions.md](dispositions.md) for each CASE ID's execution approach.
5. Package gate: [human-gate-notes.md](human-gate-notes.md).
6. QE plan: [qe-plan.md](qe-plan.md) — agent pickup at [qe-phase-status.md](qe-phase-status.md).
7. Plan gate: [qe-plan-gate-notes.md](qe-plan-gate-notes.md) before any Pass 4 script.

Do not generate scripts from this package until the QE plan gate passes. Scripts come from approved scenarios, not from reading application code.

## Contents

### Test strategy

| Document | Purpose |
|----------|---------|
| [test-strategy/](test-strategy/) | Strategy organized into the nine topics from the QE package outline |

### Test package artifacts

| Document | Purpose |
|----------|---------|
| [requirements-gaps.md](requirements-gaps.md) | Gaps and open questions; no guessing |
| [traceability-matrix.md](traceability-matrix.md) | Requirements-to-scenario coverage and case types |
| [dispositions.md](dispositions.md) | Automate, manual, or out of scope per CASE ID |
| [human-gate-notes.md](human-gate-notes.md) | Package gate approval record |
| [scenarios/](scenarios/) | Functional test scenarios by area |
| [nfr-scenarios/](nfr-scenarios/) | Non-functional scenarios |
| [integration-edge-scenarios.md](integration-edge-scenarios.md) | Index of design-derived API, data, and component edge scenarios |

### Pass 3 — QE plan

| Document | Purpose |
|----------|---------|
| [qe-plan.md](qe-plan.md) | Master plan, QE repo name, CASE→TEST map |
| [qe-phase-status.md](qe-phase-status.md) | **Start here** for TEST phase execution status |
| [qe-plan-gate-notes.md](qe-plan-gate-notes.md) | Plan gate approval record |
| [test-phases/](test-phases/) | TEST-001 … TEST-007 (eight-section shape); TEST-007 = Playwright UI |

## Related documents

- [requirements-package/](../requirements-package/)
- [solution-design-package/10-testing-strategy.md](../solution-design-package/10-testing-strategy.md)
- [implementation-package/](../implementation-package/)
- [project-control/bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md)

## Out of this package (Pass 4)

- Generated scripts, run results, and defect execution logs (after plan gate) — live on `quality-execution`
