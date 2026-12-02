# Test Phase Plan — Employee List Maintenance

**Status:** Ready for plan gate (Pass 3 draft complete) — pre–Pass 4 on this branch  
**Shape:** Canonical SDLC Phase Shape (eight sections per TEST phase)  
**QE repository name:** `employee-list-qe`  
**Artifact location:** Files stay in this shared exercise repository under [`docs/quality-package/`](.) — the QE repo name is recorded for delivery practice; do not split to a second repository today.

All TEST phase definitions are consolidated in this document. Use the phase links in the index to jump to each complete phase.

## Purpose

Decompose the approved test package into independently executable QE phases. Order is scaffolding → automate API areas → persistence → Playwright UI. Every Automate (API) and Automate (UI) CASE ID from [dispositions.md](dispositions.md) appears in exactly one TEST phase. Scripts are generated only after the plan gate; scripts come from approved scenarios, never from reading application code.

**Source of truth:** [test strategy](test-strategy/01-scope-and-objectives.md), [scenarios](scenarios/), [traceability matrix](traceability-matrix.md), and [dispositions](dispositions.md) (Pass 1 + Pass 2); [implementation plan](../implementation-package/implementation-plan.md) for PHASE coverage.

**Progress:** [qe-phase-status.md](qe-phase-status.md) — agents start there, then open the TEST Phase ID link to this document.

**Defects:** [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md) — log during Pass 4 runs; do not fix the app during a test run.

**Plan gate:** [qe-plan-gate-notes.md](qe-plan-gate-notes.md) — a person approves this plan before any script is generated.

## Phase index

| Phase ID | Phase Name | Dev phase coverage | CASE IDs (summary) |
|----------|------------|--------------------|--------------------|
| [TEST-001](#test-001) | QE Scaffolding | PHASE-000, PHASE-001 | None (foundational) |
| [TEST-002](#test-002) | List Employees API | PHASE-002 | CASE-LIST-001, CASE-LIST-003, CASE-LIST-005 |
| [TEST-003](#test-003) | Create Employee API | PHASE-003 | CASE-CRT-001–004, CASE-CRT-006–009; CASE-ACC-001, CASE-ACC-006 |
| [TEST-004](#test-004) | Edit Employee API | PHASE-004 | CASE-EDT-001–007 |
| [TEST-005](#test-005) | Activate / Deactivate API | PHASE-004 | CASE-ACT-001–011 |
| [TEST-006](#test-006) | Persistence and Concurrency | PHASE-001 (+ writes from PHASE-003/004) | CASE-PER-001–005 |
| [TEST-007](#test-007) | Playwright UI Verification | PHASE-005, PHASE-006 | CASE-LIST-002, CASE-LIST-004; CASE-SEL-001–004; CASE-CRT-005; CASE-EDT-008; CASE-ACC-002–005 |

## Scenario-to-phase map

| CASE ID | Disposition | TEST phase |
|---------|-------------|------------|
| CASE-LIST-001 | Automate (API) | TEST-002 |
| CASE-LIST-002 | Automate (UI) | TEST-007 |
| CASE-LIST-003 | Automate (API) | TEST-002 |
| CASE-LIST-004 | Automate (UI) | TEST-007 |
| CASE-LIST-005 | Automate (API) | TEST-002 |
| CASE-SEL-001 | Automate (UI) | TEST-007 |
| CASE-SEL-002 | Automate (UI) | TEST-007 |
| CASE-SEL-003 | Automate (UI) | TEST-007 |
| CASE-SEL-004 | Automate (UI) | TEST-007 |
| CASE-CRT-001 | Automate (API) | TEST-003 |
| CASE-CRT-002 | Automate (API) | TEST-003 |
| CASE-CRT-003 | Automate (API) | TEST-003 |
| CASE-CRT-004 | Automate (API) | TEST-003 |
| CASE-CRT-005 | Automate (UI) | TEST-007 |
| CASE-CRT-006 | Automate (API) | TEST-003 |
| CASE-CRT-007 | Automate (API) | TEST-003 |
| CASE-CRT-008 | Automate (API) | TEST-003 |
| CASE-CRT-009 | Automate (API) | TEST-003 |
| CASE-EDT-001 | Automate (API) | TEST-004 |
| CASE-EDT-002 | Automate (API) | TEST-004 |
| CASE-EDT-003 | Automate (API) | TEST-004 |
| CASE-EDT-004 | Automate (API) | TEST-004 |
| CASE-EDT-005 | Automate (API) | TEST-004 |
| CASE-EDT-006 | Automate (API) | TEST-004 |
| CASE-EDT-007 | Automate (API) | TEST-004 |
| CASE-EDT-008 | Automate (UI) | TEST-007 |
| CASE-ACT-001 | Automate (API) | TEST-005 |
| CASE-ACT-002 | Automate (API) | TEST-005 |
| CASE-ACT-003 | Automate (API) | TEST-005 |
| CASE-ACT-004 | Automate (API) | TEST-005 |
| CASE-ACT-005 | Automate (API) | TEST-005 |
| CASE-ACT-006 | Automate (API) | TEST-005 |
| CASE-ACT-007 | Automate (API) | TEST-005 |
| CASE-ACT-008 | Automate (API) | TEST-005 |
| CASE-ACT-009 | Automate (API) | TEST-005 |
| CASE-ACT-010 | Automate (API) | TEST-005 |
| CASE-ACT-011 | Automate (API) | TEST-005 |
| CASE-ACC-001 | Automate (API) | TEST-003 |
| CASE-ACC-002 | Automate (UI) | TEST-007 |
| CASE-ACC-003 | Automate (UI) | TEST-007 |
| CASE-ACC-004 | Automate (UI) | TEST-007 |
| CASE-ACC-005 | Automate (UI) | TEST-007 |
| CASE-ACC-006 | Automate (API) | TEST-003 |
| CASE-PER-001 | Automate (API) | TEST-006 |
| CASE-PER-002 | Automate (API) | TEST-006 |
| CASE-PER-003 | Automate (API) | TEST-006 |
| CASE-PER-004 | Automate (API) | TEST-006 |
| CASE-PER-005 | Automate (API) | TEST-006 |

## Out of this plan

- Pass 4 script bodies (created only after plan gate, one TEST phase at a time)
- Vitest / Testing Library suite (optional later; Playwright covers UI CASE IDs)
- Out-of-scope product features (delete, bulk, search/sort/filter/paging, roles, audit)
- Closing requirements open questions

## Related documents

- [01-scope-and-objectives.md](test-strategy/01-scope-and-objectives.md)
- [scenarios/](scenarios/)
- [traceability-matrix.md](traceability-matrix.md)
- [requirements-gaps.md](requirements-gaps.md)
- [dispositions.md](dispositions.md)
- [test strategy](test-strategy/01-scope-and-objectives.md)
- [qe-plan-gate-notes.md](qe-plan-gate-notes.md)
- [qe-phase-status.md](qe-phase-status.md)
- [CANONICAL-PHASE-SHAPE.md](../student-resource-files/CANONICAL-PHASE-SHAPE.md)
- [implementation-plan.md](../implementation-package/implementation-plan.md)
- [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md)

---

## TEST-001

#### Phase Identity

**Phase ID**: TEST-001

**Phase Name**: QE Scaffolding

**FR Mapping**: None (foundational)

**Dev phase coverage**: PHASE-000 Project Foundation; PHASE-001 Employee SQLite Store
**CASE IDs**: None (scaffolding only)

#### Goal

QE automation scaffolding exists under `backend/tests/qe/` with a temporary SQLite fixture and Flask test client smoke so later TEST phases can add CASE scripts without inventing harness anew.

#### Dependencies

None (plan gate must be approved before execution)

#### Plan

1. Create `backend/tests/qe/` for QE pytest modules (separate from any existing smoke tests).
2. Add a shared fixture that creates a temporary SQLite employee store and a Flask test client bound to that store.
3. Add a scaffolding smoke test that the Flask app starts and the fixture yields a usable client (no employee CASE assertions).
4. Document in a short `backend/tests/qe/README.md` that CASE scripts are generated only from approved scenarios in `docs/quality-package/scenarios/`.
5. Do not generate scripts for any CASE ID in this phase.
6. Do not open the UI or read application domain code to invent scenarios.

#### Outcome

- `backend/tests/qe/` exists.
- Temp SQLite + Flask test client fixture exists.
- Scaffolding smoke test exists and can be collected by pytest.
- No CASE-ID script files yet.

#### Automated Verification (AI Gate)

1. From `backend/`, run `pytest tests/qe/ -q` (or the equivalent path once created).
2. Confirm pytest collects the scaffolding smoke test only.

**Expected**:
- Scaffolding smoke test passes.
- No CASE-ID modules are required for this phase to pass.

#### Human Verification (Human Gate)

1. Confirm scaffolding does not embed assertions for any CASE ID.
2. Confirm the fixture uses a temporary SQLite file, not a shared production DB path.
3. Confirm scripts will be authored from scenarios, not by copying application source.

#### Success Criteria

- ✅ `backend/tests/qe/` directory exists
- ✅ Temp SQLite + Flask client fixture exists
- ✅ Scaffolding smoke test passes
- ✅ No CASE scripts were added in this phase
- ✅ Plan gate was approved before this phase ran

---

## TEST-002

#### Phase Identity

**Phase ID**: TEST-002

**Phase Name**: List Employees API

**FR Mapping**: FR-1 Display employee list

**Dev phase coverage**: PHASE-002 List Employees API
**CASE IDs**: CASE-LIST-001, CASE-LIST-003, CASE-LIST-005

#### Goal

Approved list CASE IDs have generated pytest scripts that were human-reviewed, run against the built API, and recorded with pass/fail and any defects logged.

#### Dependencies

- [TEST-001](#test-001) QE Scaffolding

#### Plan

1. Generate one pytest module (or clearly named tests) under `backend/tests/qe/` from CASE-LIST-001, CASE-LIST-003, and CASE-LIST-005 only — use Given/When/Then from [list-and-display.md](scenarios/list-and-display.md).
2. Stop for human review of every generated script before any run.
3. Execute the reviewed scripts against the built Flask app using the TEST-001 fixture.
4. Record results (pass/fail per CASE ID).
5. Log any failure in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md) with number, date, TEST-002, and impact type; do not fix the app during the run.
6. Do not add Manual CASE IDs (CASE-LIST-002, CASE-LIST-004) — those belong to TEST-007.

#### Outcome

- Scripts exist for CASE-LIST-001, CASE-LIST-003, CASE-LIST-005.
- Human review completed before first run.
- Run results recorded per CASE ID.
- Defects logged if any failures occurred.

#### Automated Verification (AI Gate)

1. Run `pytest` for the TEST-002 QE module(s) under `backend/tests/qe/`.
2. Confirm each of CASE-LIST-001, CASE-LIST-003, CASE-LIST-005 has a corresponding test.

**Expected**:
- Tests collect and report per CASE ID.
- Failures are reflected in results and the bugs log, not silently skipped.

#### Human Verification (Human Gate)

1. Confirm scripts match the approved scenarios, not reverse-engineered from application code.
2. Confirm only the three Automate list CASE IDs are in scope for this phase.
3. Confirm defects (if any) were logged and not fixed during the run.

#### Success Criteria

- ✅ Scripts generated for CASE-LIST-001, CASE-LIST-003, CASE-LIST-005
- ✅ Human reviewed scripts before run
- ✅ Results recorded for each CASE ID
- ✅ Defects logged without app fixes during the run
- ✅ Manual list CASE IDs left for TEST-007

---

## TEST-003

#### Phase Identity

**Phase ID**: TEST-003

**Phase Name**: Create Employee API

**FR Mapping**: FR-3 Create employee; FR-7 Equal access to functions

**Dev phase coverage**: PHASE-003 Create Employee API
**CASE IDs**: CASE-CRT-001, CASE-CRT-002, CASE-CRT-003, CASE-CRT-004, CASE-CRT-006, CASE-CRT-007, CASE-CRT-008, CASE-CRT-009, CASE-ACC-001, CASE-ACC-006

#### Goal

Approved create and API-level access/feedback CASE IDs have generated pytest scripts that were human-reviewed, run against the built API, and recorded with pass/fail and any defects logged.

#### Dependencies

- [TEST-001](#test-001) QE Scaffolding
- [TEST-002](#test-002) List Employees API

#### Plan

1. Generate pytest coverage under `backend/tests/qe/` from the CASE IDs listed in Phase Identity only — use scenarios in [create-employee.md](scenarios/create-employee.md) and the Automate access cases in [access-and-feedback.md](scenarios/access-and-feedback.md).
2. Stop for human review of every generated script before any run.
3. Execute the reviewed scripts against the built Flask app.
4. Record results per CASE ID.
5. Log failures in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md) with number, date, TEST-003, and impact type; do not fix during the run.
6. Do not include CASE-CRT-005 or Manual CASE-ACC-002–005 (TEST-007).

#### Outcome

- Scripts exist for all ten CASE IDs in this phase.
- Human review completed before first run.
- Run results recorded per CASE ID.
- Defects logged if any failures occurred.

#### Automated Verification (AI Gate)

1. Run `pytest` for the TEST-003 QE module(s).
2. Confirm each listed CASE ID has a corresponding test.

**Expected**:
- Create success, validation failures, duplicate names, optional/invalid status, ignored client id, no-role access, and failure message body are covered.
- Failures appear in results and bugs log when present.

#### Human Verification (Human Gate)

1. Confirm scripts match approved scenarios, including design-delta CASE IDs, without rewriting requirements.
2. Confirm CASE-CRT-005 remains excluded (Playwright UI / TEST-007).
3. Confirm defects (if any) were logged and not fixed during the run.

#### Success Criteria

- ✅ Scripts generated for all ten CASE IDs in this phase
- ✅ Human reviewed scripts before run
- ✅ Results recorded for each CASE ID
- ✅ Defects logged without app fixes during the run
- ✅ Manual create/access CASE IDs left for TEST-007

---

## TEST-004

#### Phase Identity

**Phase ID**: TEST-004

**Phase Name**: Edit Employee API

**FR Mapping**: FR-4 Edit employee

**Dev phase coverage**: PHASE-004 Edit, Activate, and Deactivate API
**CASE IDs**: CASE-EDT-001, CASE-EDT-002, CASE-EDT-003, CASE-EDT-004, CASE-EDT-005, CASE-EDT-006, CASE-EDT-007

#### Goal

Approved edit CASE IDs have generated pytest scripts that were human-reviewed, run against the built API, and recorded with pass/fail and any defects logged.

#### Dependencies

- [TEST-001](#test-001) QE Scaffolding
- [TEST-003](#test-003) Create Employee API

#### Plan

1. Generate pytest coverage under `backend/tests/qe/` from CASE-EDT-001 through CASE-EDT-007 only — use [edit-employee.md](scenarios/edit-employee.md).
2. Stop for human review of every generated script before any run.
3. Execute the reviewed scripts against the built Flask app.
4. Record results per CASE ID.
5. Log failures in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md) with number, date, TEST-004, and impact type; do not fix during the run.
6. Do not include CASE-EDT-008 (Manual) or activate/deactivate CASE IDs (TEST-005).

#### Outcome

- Scripts exist for CASE-EDT-001 through CASE-EDT-007.
- Human review completed before first run.
- Run results recorded per CASE ID.
- Defects logged if any failures occurred.

#### Automated Verification (AI Gate)

1. Run `pytest` for the TEST-004 QE module(s).
2. Confirm each of CASE-EDT-001–007 has a corresponding test.

**Expected**:
- Name update, validation reject, status unchanged, duplicate names, partial edit, ignore status on edit, and unknown id are covered.
- Failures appear in results and bugs log when present.

#### Human Verification (Human Gate)

1. Confirm scripts match approved scenarios, not application source.
2. Confirm CASE-EDT-008 and ACT CASE IDs are excluded from this phase.
3. Confirm defects (if any) were logged and not fixed during the run.

#### Success Criteria

- ✅ Scripts generated for CASE-EDT-001 through CASE-EDT-007
- ✅ Human reviewed scripts before run
- ✅ Results recorded for each CASE ID
- ✅ Defects logged without app fixes during the run
- ✅ Manual edit and activate CASE IDs left for later phases

---

## TEST-005

#### Phase Identity

**Phase ID**: TEST-005

**Phase Name**: Activate / Deactivate API

**FR Mapping**: FR-5 Activate employee; FR-6 Deactivate employee

**Dev phase coverage**: PHASE-004 Edit, Activate, and Deactivate API
**CASE IDs**: CASE-ACT-001, CASE-ACT-002, CASE-ACT-003, CASE-ACT-004, CASE-ACT-005, CASE-ACT-006, CASE-ACT-007, CASE-ACT-008, CASE-ACT-009, CASE-ACT-010, CASE-ACT-011

#### Goal

Approved activate/deactivate CASE IDs have generated pytest scripts that were human-reviewed, run against the built API, and recorded with pass/fail and any defects logged.

#### Dependencies

- [TEST-001](#test-001) QE Scaffolding
- [TEST-004](#test-004) Edit Employee API

#### Plan

1. Generate pytest coverage under `backend/tests/qe/` from CASE-ACT-001 through CASE-ACT-011 only — use [activate-deactivate.md](scenarios/activate-deactivate.md).
2. Stop for human review of every generated script before any run.
3. Execute the reviewed scripts against the built Flask app.
4. Record results per CASE ID.
5. Log failures in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md) with number, date, TEST-005, and impact type; do not fix during the run.
6. Do not re-implement edit CASE IDs already covered in TEST-004 except where CASE-ACT-008 asserts edit does not change status.

#### Outcome

- Scripts exist for CASE-ACT-001 through CASE-ACT-011.
- Human review completed before first run.
- Run results recorded per CASE ID.
- Defects logged if any failures occurred.

#### Automated Verification (AI Gate)

1. Run `pytest` for the TEST-005 QE module(s).
2. Confirm each CASE-ACT-001–011 has a corresponding test.

**Expected**:
- Activate/deactivate success, repeat status, name unchanged, row kept, edit vs status separation, unknown id, and ignore names on status ops are covered.
- Failures appear in results and bugs log when present.

#### Human Verification (Human Gate)

1. Confirm scripts match approved scenarios, including design-delta unknown-id and ignore-names cases.
2. Confirm all eleven ACT CASE IDs are present and no Manual UI CASE IDs were added.
3. Confirm defects (if any) were logged and not fixed during the run.

#### Success Criteria

- ✅ Scripts generated for CASE-ACT-001 through CASE-ACT-011
- ✅ Human reviewed scripts before run
- ✅ Results recorded for each CASE ID
- ✅ Defects logged without app fixes during the run
- ✅ Scope limited to activate/deactivate CASE IDs listed above

---

## TEST-006

#### Phase Identity

**Phase ID**: TEST-006

**Phase Name**: Persistence and Concurrency

**FR Mapping**: None (NFR-4 Durability; NFR-5 Accuracy under concurrent use)

**Dev phase coverage**: PHASE-001 Employee SQLite Store (store under write paths from PHASE-003 and PHASE-004)
**CASE IDs**: CASE-PER-001, CASE-PER-002, CASE-PER-003, CASE-PER-004, CASE-PER-005

#### Goal

Approved persistence and concurrency CASE IDs have generated pytest scripts that were human-reviewed, run against the built store/API, and recorded with pass/fail and any defects logged.

#### Dependencies

- [TEST-001](#test-001) QE Scaffolding
- [TEST-003](#test-003) Create Employee API
- [TEST-005](#test-005) Activate / Deactivate API

#### Plan

1. Generate pytest coverage under `backend/tests/qe/` from CASE-PER-001 through CASE-PER-005 only — use [persistence-concurrency.md](nfr-scenarios/persistence-concurrency.md).
2. Use a temporary SQLite file and a new Flask client on the same file where CASE-PER-001 requires restart/return behaviour.
3. For CASE-PER-003 and CASE-PER-004, use sequential overlapping write requests (sufficient per scenario).
4. Stop for human review of every generated script before any run.
5. Execute the reviewed scripts; record results per CASE ID.
6. Log failures in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md) with number, date, TEST-006, and impact type; do not fix during the run.

#### Outcome

- Scripts exist for CASE-PER-001 through CASE-PER-005.
- Human review completed before first run.
- Run results recorded per CASE ID.
- Defects logged if any failures occurred.

#### Automated Verification (AI Gate)

1. Run `pytest` for the TEST-006 QE module(s).
2. Confirm each of CASE-PER-001–005 has a corresponding test.

**Expected**:
- Persist after new client, rejected write not stored, overlapping writes leave complete rows, and success-after-commit behaviour are covered.
- Failures appear in results and bugs log when present.

#### Human Verification (Human Gate)

1. Confirm scripts prove NFR-4/NFR-5 from scenarios, not from informal timing guesses.
2. Confirm no performance CASE IDs for NFR-2/NFR-3 were invented.
3. Confirm defects (if any) were logged and not fixed during the run.

#### Success Criteria

- ✅ Scripts generated for CASE-PER-001 through CASE-PER-005
- ✅ Human reviewed scripts before run
- ✅ Results recorded for each CASE ID
- ✅ Defects logged without app fixes during the run
- ✅ Waived NFRs remain out of scope

---

## TEST-007

#### Phase Identity

**Phase ID**: TEST-007

**Phase Name**: Playwright UI Verification

**FR Mapping**: FR-1 Display employee list; FR-2 Select employee for operations; FR-3 Create employee (UI form aspects); FR-4 Edit employee (UI pre-fill); FR-7 Equal access to functions; UI-7 Feedback

**Dev phase coverage**: PHASE-005 Single-Page List and Selection; PHASE-006 Create, Edit, Status Controls, and Outcome Banner
**CASE IDs**: CASE-LIST-002, CASE-LIST-004, CASE-SEL-001, CASE-SEL-002, CASE-SEL-003, CASE-SEL-004, CASE-CRT-005, CASE-EDT-008, CASE-ACC-002, CASE-ACC-003, CASE-ACC-004, CASE-ACC-005

#### Goal

Approved Automate (UI) CASE IDs have Playwright scripts that were human-reviewed, run against the Vite page + Flask API (dedicated temp SQLite), and recorded with pass/fail and any defects logged.

#### Dependencies

- [TEST-001](#test-001) QE Scaffolding
- [TEST-002](#test-002) List Employees API
- [TEST-003](#test-003) Create Employee API
- [TEST-004](#test-004) Edit Employee API
- [TEST-005](#test-005) Activate / Deactivate API

#### Plan

1. Ensure Playwright Test **1.65.0** is installed under `frontend/` per [02-tech-stack.md](../solution-design-package/02-tech-stack.md).
2. Generate Playwright specs under `frontend/e2e/` from the CASE IDs in Phase Identity only — use Given/When/Then from the approved scenario files (not by inventing steps from reading application source beyond necessary selectors).
3. Pilot first: CASE-LIST-002; then add the remaining UI CASE IDs in the same phase until all twelve are covered.
4. Stop for human review of each new script (or batch) before first run of that script.
5. Execute reviewed specs with `npx playwright test` (config starts Vite + Flask with `EMPLOYEE_DATABASE_PATH` temp DB).
6. Record results per CASE ID in `run-results.md` in the `quality-execution` repository.
7. Log failures in [bugs-and-issues-log.md](../project-control/bugs-and-issues-log.md); do not fix the app during the run.
8. Do not add Vitest / Testing Library as a required gate in this phase.

#### Outcome

- Playwright specs exist for all twelve Automate (UI) CASE IDs (pilot may land CASE-LIST-002 first, then the rest).
- Human review completed before first run of each new script batch.
- Run results recorded per CASE ID.
- Defects logged if any failures occurred.

#### Automated Verification (AI Gate)

1. Run `npx playwright test` from `frontend/` for the TEST-007 specs.
2. Confirm each listed CASE ID has a corresponding spec (or tagged test).

**Expected**:
- UI observables match approved scenarios.
- Failures appear in results and bugs log when present.

#### Human Verification (Human Gate)

1. Confirm scripts match approved scenarios, not reverse-engineered product behaviour beyond selectors.
2. Confirm Flask uses a temp `EMPLOYEE_DATABASE_PATH` for deterministic empty-list runs.
3. Confirm defects (if any) were logged and not fixed during the run.

#### Success Criteria

- ✅ Playwright coverage for all twelve Automate (UI) CASE IDs
- ✅ Human reviewed scripts before run
- ✅ Results recorded for each CASE ID
- ✅ Defects logged without app fixes during the run
- ✅ Vitest not required to close these CASE IDs
