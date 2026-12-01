# Resilience and Disaster Recovery

**Status:** Draft

## Existing expectations

SQLite is the system of record and success is returned after a write commits; committed records must remain available after a restart or later visit (NFR-4). The tool is expected to be available during normal business hours, with no formal uptime commitment (NFR-8). See [Database Design](05-database-design.md).

Persistence through restart alone does not establish recovery from storage loss, corruption, or an accidental deployment.

## Decisions and verification needed

- Assign ownership of backups, restoration, and incident response.
- Select a SQLite-consistent backup method that is safe while the database is in use, and decide backup frequency, storage, protection, and retention under the organization's data policy.
- Agree recovery point and recovery time objectives; none are currently specified.
- Define a restore procedure and test it using a copy of the database, including verification of committed employee records and preservation of IDs.
- Decide how to handle unavailable storage or failed commits: the API must report failure rather than success, and no partial change should be presented as saved.

No backup, failover, recovery procedure, or recovery guarantee is currently specified as implemented.
