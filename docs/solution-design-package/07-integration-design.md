# Integration Design

**Status:** Draft

## Application interfaces

The React page calls the Flask API over HTTP using JSON; Flask reads and writes the shared SQLite database. The API contract is defined in [API Design](06-api-design.md), and the data model in [Database Design](05-database-design.md).

The page and API may use different origins in local development. The existing stack specifies Flask-Cors for that case; permitted production origins and routing are deployment decisions, not yet specified ([Technology Stack](01-technology-stack.md)).

## External boundaries

- Authorization to reach both the page and API is provided outside this capability. The provider and enforcement mechanism are not yet specified; see [Security Design](08-security-design.md).
- No HR, payroll, directory, notification, import, or export integrations are included in this release ([Out of Scope](../requirements-package/11-out-of-scope.md)).
- No external identifier mapping is designed. The employee ID is assigned by the store; whether it must relate to an HR or payroll identifier remains open.

## Open integration decisions

The hosting topology, API base URL configuration, production origins, and external authorization boundary need to be agreed before deployment. See [Risks, Assumptions, and Open Questions](15-risks-assumptions-and-open-questions.md).
