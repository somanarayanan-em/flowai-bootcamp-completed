# Design Decisions

**Status:** Draft summary

This index records decisions already described in the existing design. It does not change their original approval status or resolve conflicts between documents.

| Decision | Source |
|----------|--------|
| One React page, Flask API, and shared SQLite store | [Solution Architecture](02-solution-architecture.md), [Technology Stack](01-technology-stack.md) |
| Show all employees and keep selection in page state | [Frontend Design](03-frontend-design.md), [Solution Architecture](02-solution-architecture.md) |
| Assign permanent IDs in the store; allow duplicate names; keep inactive records | [Database Design](05-database-design.md), [Business Logic](16-business-logic.md) |
| Validate on the server and report successful writes only after commit | [Backend Design](04-backend-design.md), [API Design](06-api-design.md) |
| All authorized users have the same capabilities; authorization is external | [Security Design](08-security-design.md) |
| Do not add HR integrations, dashboards, or reports to this release | [Integration Design](07-integration-design.md), [Dashboard and Reporting Design](09-dashboard-and-reporting-design.md) |

Open design conflicts and unchosen operational decisions are listed in [Risks, Assumptions, and Open Questions](15-risks-assumptions-and-open-questions.md).
