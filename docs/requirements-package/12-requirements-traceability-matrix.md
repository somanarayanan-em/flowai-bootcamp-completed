# Requirements Traceability Matrix

The links below point to the source requirements and existing acceptance criteria. A dash means no existing criterion explicitly covers that requirement in full; it does not mean the requirement is out of scope. The matrix does not add or replace acceptance criteria.

## Functional requirements

| Requirement | Existing acceptance criteria |
|-------------|------------------------------|
| [FR-1: Display employee list](05-functional-requirements.md) | [AC-1, AC-2](11-acceptance-criteria.md) |
| [FR-2: Select employee for operations](05-functional-requirements.md) | [AC-3](11-acceptance-criteria.md) |
| [FR-3: Create employee](05-functional-requirements.md) | [AC-4, AC-5](11-acceptance-criteria.md) |
| [FR-4: Edit employee](05-functional-requirements.md) | [AC-7](11-acceptance-criteria.md) |
| [FR-5: Activate employee](05-functional-requirements.md) | [AC-8, AC-10](11-acceptance-criteria.md) |
| [FR-6: Deactivate employee](05-functional-requirements.md) | [AC-9](11-acceptance-criteria.md) |
| [FR-7: Equal access to functions](05-functional-requirements.md) | [AC-11](11-acceptance-criteria.md) |

## Business rules

| Requirement | Existing acceptance criteria |
|-------------|------------------------------|
| [BR-1: Required fields](06-business-rules.md) | [AC-5](11-acceptance-criteria.md) covers blank names on create; whitespace-only names and invalid edits are not explicit. |
| [BR-2: Employee ID is unique and permanent](06-business-rules.md) | [AC-4](11-acceptance-criteria.md) covers assignment and uniqueness; permanence and non-editability are not explicit. |
| [BR-3: Duplicate names are allowed](06-business-rules.md) | [AC-6](11-acceptance-criteria.md) covers create; duplicate names on edit are not explicit. |
| [BR-4: Status values](06-business-rules.md) | [AC-4](11-acceptance-criteria.md) covers the active default; rejection of other values is not explicit. |
| [BR-5: Status changes only through activate and deactivate](06-business-rules.md) | [AC-7](11-acceptance-criteria.md) covers preserving status on edit; preserving names on status change is not explicit. |
| [BR-6: Repeating a status change is harmless](06-business-rules.md) | [AC-10](11-acceptance-criteria.md) covers repeated activation; repeated deactivation is not explicit. |
| [BR-7: Deactivation is not deletion](06-business-rules.md) | [AC-9](11-acceptance-criteria.md) |
| [BR-8: Rejected changes leave the record untouched](06-business-rules.md) | [AC-5](11-acceptance-criteria.md) covers rejected creates; rejected edits are not explicit. |

## UI and non-functional requirements

| Requirement | Existing acceptance criteria |
|-------------|------------------------------|
| [UI-1: Single page](15-ui-interaction-requirements.md) | — |
| [UI-2: Employee list](15-ui-interaction-requirements.md) | [AC-1, AC-2](11-acceptance-criteria.md) |
| [UI-3: Selecting an employee](15-ui-interaction-requirements.md) | [AC-3](11-acceptance-criteria.md) |
| [UI-4: Create](15-ui-interaction-requirements.md) | [AC-4, AC-5](11-acceptance-criteria.md) cover creation and validation; form controls are not explicit. |
| [UI-5: Edit](15-ui-interaction-requirements.md) | [AC-7](11-acceptance-criteria.md) covers the result; pre-filled controls are not explicit. |
| [UI-6: Activate and deactivate](15-ui-interaction-requirements.md) | [AC-8, AC-9](11-acceptance-criteria.md) cover the results; controls are not explicit. |
| [UI-7: Feedback](15-ui-interaction-requirements.md) | [AC-12](11-acceptance-criteria.md) |
| [NFR-1 to NFR-8](09-non-functional-requirements.md) | — No dedicated acceptance criteria are currently documented for these operational expectations. |
