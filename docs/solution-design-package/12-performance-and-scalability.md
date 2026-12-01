# Performance and Scalability

**Status:** Draft

## Requirements and current approach

- The solution serves an organization-sized list on the order of hundreds of employee records, displaying all rows on one page without paging (NFR-2).
- List and maintenance operations should feel immediate in normal use, a few seconds at most (NFR-3). No more precise latency percentile, load profile, or measurement method has been agreed.
- The React page loads the complete list from Flask, which reads the shared SQLite store ([Solution Architecture](02-solution-architecture.md)).
- Search, filtering, sorting, and paging are out of scope for this release.

## Verification to define

Agree representative data volumes, concurrent-user and write workloads, test environment, and measurable response-time criteria. Verify both API and page behavior, including concurrent updates, before claiming the NFRs are met. The existing [Testing Strategy](17-testing-strategy.md) does not yet define this performance test.

The scale at which SQLite, a single shared store, or full-list rendering becomes inadequate has not been measured. A topology or scope change requires review rather than assuming horizontal scaling is available.
