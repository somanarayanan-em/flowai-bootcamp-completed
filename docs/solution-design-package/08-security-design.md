# Security Design

**Status:** Scaffold  
**Source:** `docs/requirements-package/03-user-access.md`, FR-7, NFR-6, NFR-7

## Purpose

Record the access boundary for this capability. Do not design login, accounts, tokens, or roles.

## Trust boundary

The user is assumed to be authorized before reaching the tool. This solution does not manage sign-in. The external mechanism must protect both the page and API; its provider, enforcement point, and deployment configuration are not yet specified.

## Authorization in this release

| Capability | Allowed for anyone who can use the tool |
|------------|-----------------------------------------|
| View the employee list | Yes |
| Select an employee record | Yes |
| Create | Yes |
| Edit | Yes |
| Activate | Yes |
| Deactivate | Yes |

No additional role checks (FR-7).

## Personal data

Employee names are personal information and must be handled according to the organization's data protection policy (NFR-7). Controls for storage, transport, diagnostics, and backups require deployment and policy decisions; they are not specified here.

## Out of this design

- Separate roles (view-only vs edit)
- Approval workflows
- Account or sign-in management
- Audit trail of who changed what and when
- Restricting some users to a subset of operations

## Related design documents

- [02-solution-architecture.md](02-solution-architecture.md)
- [04-backend-design.md](04-backend-design.md)

## Traceability

| Design section | Requirement IDs |
|----------------|-----------------|
| Equal access | FR-7, user access table |
| Auth outside | NFR-6 |
| Personal data | NFR-7 |
