# Dependencies, Risks, and Open Questions

## Dependencies

- Authorization to reach the tool is provided outside this capability ([Permissions and Access Control](08-permissions-and-access-control.md)).
- Employee names must be handled according to the organization's data protection policy ([NFR-7](09-non-functional-requirements.md)).
- The initial roster depends on current employees being entered one at a time ([Scope and Assumptions](03-scope-assumptions-and-constraints.md)).

## Risks to review

- Manual initial entry may be time-consuming or lead to incomplete or incorrect records.
- Duplicate names are allowed, so maintainers need to distinguish records by employee ID when selecting the right person.
- Concurrent maintenance could lead to lost updates unless the accuracy requirement is met.
- External authorization and the applicable data protection policy need to be available for the capability to be used appropriately.

## Open questions

These questions are retained from the existing package. Questions that would change the documented release scope or behavior require a decision before the requirements are revised.

- Is a bulk import needed for the initial load, or is manual entry of every employee acceptable? Bulk import is currently out of scope.
- Is the employee ID ever shown to users as something meaningful, or is it only an internal identifier? The current UI and acceptance criteria show it; if it must match an existing HR or payroll number, that would conflict with system assignment.
- When someone leaves and later returns, should their original record be reactivated or should a new one be created?
- As the list grows, will search, sorting, or filtering by status be needed to find a record quickly? These are currently out of scope.
- Is a record of who changed what and when required? An audit trail is currently out of scope.
- Should the list default to showing inactive employees, or hiding them? Current requirements specify that inactive employees are visible.
- FR-3 allows an unspecified alternative to the active status at creation, while BR-4 specifies that newly created employees are active. Is an alternative creation status intended?
