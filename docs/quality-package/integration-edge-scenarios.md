# Integration and Edge Scenarios

This sibling index surfaces scenarios introduced or sharpened by the approved solution design. Their canonical Given/When/Then definitions remain in the functional or non-functional scenario files so CASE IDs are not duplicated.

## API and data-contract edges

| CASE IDs | Behavior | Canonical scenarios |
|----------|----------|---------------------|
| CASE-LIST-005 | Empty API list is a successful empty collection | [List and display](scenarios/list-and-display.md) |
| CASE-CRT-007–009 | Optional/invalid create status; client-supplied ID ignored | [Create employee](scenarios/create-employee.md) |
| CASE-EDT-005–007 | Partial edit; ignore status in edit body; unknown ID | [Edit employee](scenarios/edit-employee.md) |
| CASE-ACT-009–011 | Unknown IDs and ignored name fields on status operations | [Activate and deactivate](scenarios/activate-deactivate.md) |
| CASE-ACC-006 | Failure response carries a plain message | [Access and feedback](scenarios/access-and-feedback.md) |
| CASE-PER-005 | A write is not reported successful before commit | [Persistence and concurrency](nfr-scenarios/persistence-concurrency.md) |

## Cross-component and persistence edges

| CASE IDs | Behavior | Canonical scenarios |
|----------|----------|---------------------|
| CASE-LIST-002, CASE-LIST-004 | Empty-state presentation and single-page UI | [List and display](scenarios/list-and-display.md) |
| CASE-SEL-001–004 | Page selection targets the selected employee; no selection API | [Selection](scenarios/selection.md) |
| CASE-CRT-004–005, CASE-EDT-004, CASE-EDT-008 | Duplicate names remain distinct; create form omits ID; edit fields reflect selection | [Create employee](scenarios/create-employee.md), [Edit employee](scenarios/edit-employee.md) |
| CASE-ACT-003–004, CASE-ACT-007 | Repeated status actions succeed; inactive record remains usable | [Activate and deactivate](scenarios/activate-deactivate.md) |
| CASE-ACC-002–005 | UI access and visible action feedback | [Access and feedback](scenarios/access-and-feedback.md) |
| CASE-PER-001–004 | Persistence, rejected writes, and overlapping writes | [Persistence and concurrency](nfr-scenarios/persistence-concurrency.md) |
