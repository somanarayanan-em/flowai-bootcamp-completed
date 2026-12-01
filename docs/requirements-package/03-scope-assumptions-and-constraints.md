# Scope, Assumptions, and Constraints

## Scope

This release provides one shared employee list and allows authorized users to create records, correct names, and activate or deactivate employees. Active and inactive records remain visible and selectable. See [Functional Requirements](05-functional-requirements.md) and [Out of Scope](10-out-of-scope.md) for details.

## Constraints

- The interface is a single, plain functional page; the employee list is displayed without paging.
- Each record contains an assigned employee ID, first name, last name, and active or inactive status.
- Authorization is handled outside this capability; all authorized users have the same maintenance permissions.
- Initial population is manual; bulk import is out of scope for this release.

## Assumptions

- There is one shared employee list for the whole organization, not a separate list per user or per team.
- The tool starts empty. Every current employee is added through the create function, one at a time, as part of initial setup.
- Authorization to reach the tool is granted outside this capability; the tool does not manage accounts or sign-in.
- Everyone with access is trusted to maintain records correctly, so no approvals or review steps are needed.
- A person's name is captured as a single first name and a single last name, entered as free text.
- Active and inactive are understood the same way by everyone using the list, so the terms need no further definition here.
- Employee records are never deleted; deactivation covers people who leave.

Open questions are recorded in [Dependencies, Risks, and Open Questions](13-dependencies-risks-and-open-questions.md).
