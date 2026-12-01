# Observability

**Status:** Draft

## Current design

The user interface communicates the success or failure of maintenance actions ([Frontend Design](03-frontend-design.md)); this is user feedback, not an operational monitoring system.

No logging platform, metrics system, alerting channel, health endpoint, or retention period has been selected. An employee-change audit trail is out of scope ([Out of Scope](../requirements-package/11-out-of-scope.md)).

## Operational decisions needed

- Decide how operators will detect application, authorization-boundary, and database failures during normal business hours.
- Define what diagnostic information is needed, who can access it, and retention in line with the organization's personal-data policy. Avoid exposing employee names or other personal data unnecessarily.
- Decide how failed writes and availability issues are surfaced to operators without presenting failures as successful operations.

These are proposals for further design, not implemented monitoring or an approved audit feature.
