# Risks, Assumptions, and Open Questions

**Status:** Draft

## Assumptions

- One organization-wide employee list starts empty and is populated one employee at a time.
- Users are authorized outside the application and all authorized users have equal capabilities.
- The current design uses React, Flask, and a single SQLite store.

See [Requirements Assumptions and Open Questions](../requirements-package/10-assumptions-open-questions.md) and [Solution Architecture](02-solution-architecture.md).

## Risks and design gaps

- **Concurrency:** NFR-5 prohibits silently discarding saved changes. Atomic SQLite transactions prevent partial writes but do not by themselves prevent a stale edit from overwriting a previously committed edit. The current design does not specify conflict detection or resolution, and the proposed concurrency test only checks partial writes. A design and verification decision is needed.
- **Authorization:** The external enforcement mechanism and the means of preventing direct unauthorized API access are unspecified.
- **Persistence and recovery:** The deployment topology, persistent storage, backup, and restoration are unspecified; a database file alone does not guarantee disaster recovery.
- **Performance:** The expected workload and a measurable performance test have not been defined.
- **Personal data:** The operational handling of employee names, including diagnostic data and backups, needs to be aligned with the organization's policy.
- **Version pins:** The existing approved stack records specific versions; their availability and compatibility have not been verified by this document.

## Open questions and conflicts

- The requirements leave bulk import, ID meaning, rehire behavior, future search/filtering, audit history, and inactive visibility open. Current release scope excludes bulk import, search/filtering, and audit history, and requires inactive records to be visible.
- FR-3 allows status to be specified at creation, while BR-4 says a newly created employee is Active. The API and business logic allow an explicit Inactive status, while the architecture and database lifecycle describe Active creation. Which behavior is approved?
- What external authorization mechanism protects the page and every API route, and what deployment configuration enforces it?
- How should simultaneous edits be detected and handled without silently losing a saved change?
- What hosting topology, API routing, backup/restore procedure, operational monitoring, recovery objectives, and performance test criteria are required?
