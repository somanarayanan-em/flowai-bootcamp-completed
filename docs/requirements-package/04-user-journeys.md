# User Journeys

The actor in each journey is an authorized employee record maintainer. See [Stakeholders and Personas](02-stakeholders-and-personas.md) and [Permissions and Access Control](08-permissions-and-access-control.md).

## View and select

1. The maintainer opens the tool and sees all active and inactive employees, or an empty-list indication if no records exist.
2. The maintainer selects an employee; the selected record is visibly identified for subsequent actions.

Sources: [FR-1, FR-2](05-functional-requirements.md), [UI-2, UI-3](15-ui-interaction-requirements.md), and [AC-1 to AC-3](11-acceptance-criteria.md).

## Create an employee

1. The maintainer enters a first name and last name and submits the create form.
2. The tool assigns an employee ID, creates the employee as active, and displays the record in the list.
3. If a required name is missing or only spaces, the tool rejects the create and explains what to correct.

Sources: [FR-3](05-functional-requirements.md), [BR-1, BR-4, BR-8](06-business-rules.md), and [AC-4, AC-5](11-acceptance-criteria.md).

## Correct a name

1. The maintainer selects an employee and updates the pre-filled first and/or last name.
2. On successful submission, the list reflects the new name and the employee's status is unchanged.
3. If a required name is missing or only spaces, the tool rejects the edit, leaves the record unchanged, and explains what to correct.

Sources: [FR-4](05-functional-requirements.md), [BR-1, BR-5, BR-8](06-business-rules.md), and [AC-7](11-acceptance-criteria.md).

## Change employee status

1. The maintainer selects an employee and chooses activate or deactivate.
2. The list shows the resulting status. Deactivated employees remain visible and selectable.
3. Repeating an action for an employee already in that status leaves the status unchanged and is not an error.

Sources: [FR-5, FR-6](05-functional-requirements.md), [BR-6, BR-7](06-business-rules.md), and [AC-8 to AC-10](11-acceptance-criteria.md).

The tool communicates the outcome of each action ([UI-7](15-ui-interaction-requirements.md)).
