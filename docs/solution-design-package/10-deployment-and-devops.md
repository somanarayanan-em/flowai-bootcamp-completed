# Deployment and DevOps

**Status:** Draft

## Deployment shape

The designed components are a React single page, a Flask API, and one shared SQLite database ([Solution Architecture](02-solution-architecture.md)). The runtime and library choices are listed in [Technology Stack](01-technology-stack.md). No hosting platform, production server, pipeline, or release procedure has been selected.

## Deployment conditions to resolve

- The externally provided authorization boundary must protect both the page and every API route before they are reachable by users ([Security Design](08-security-design.md)).
- The SQLite database must reside on persistent storage available to the Flask process, rather than only in a disposable deployment filesystem; restart must not lose committed changes (NFR-4).
- A deployment must preserve the one shared database and avoid introducing unsupported concurrent access to independent copies. The hosting topology and SQLite storage/locking compatibility remain to be decided.
- Production API routing, allowed origins, configuration, migration and rollback procedures, and operational ownership are not yet specified.
- The [Testing Strategy](17-testing-strategy.md) describes proposed verification, but no CI/CD tool or automated release gate is currently defined.

Availability during normal business hours is required; no formal uptime commitment is specified (NFR-8). Backup and recovery decisions are tracked in [Resilience and Disaster Recovery](13-resilience-and-disaster-recovery.md).
