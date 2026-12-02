# 05 — Test Audience and Roles

## Product actor and authorization boundary

The product actor is any user already authorized to reach the tool. Once inside, that user can create, edit, activate, and deactivate; there is no in-app role differentiation. QE verifies this boundary through CASE-ACC-001 and CASE-ACC-002. It does not test identity proofing, authentication, authorization grant, or access denial because those belong to the external access-control system (FR-7, NFR-6).

The requirements do not define separate employee, manager, administrator, or HR roles. Do not create test personas or role-specific expected results for them.

## QE responsibilities evidenced by this workflow

| Responsibility | Test-package action |
|----------------|---------------------|
| Scenario author | Derive CASEs from requirements first and label design deltas |
| Package approver | Approve the Pass 1/Pass 2 package gate |
| QE plan approver | Approve the TEST-phase plan before script generation |
| Script reviewer | Review generated scripts against their approved CASE before first execution |
| QE executor | Run only the CASE IDs in the active TEST phase and record results |
| Product/requirements owner | Resolve open questions or approve requirement changes; QE does not decide them |
| Implementer / defect owner | Remediate logged defects outside the test run and provide a build for agreed retest |

One person may perform more than one responsibility in this exercise; no segregation-of-duties rule or named organizational roles are specified. The responsibilities describe the required handoffs, not a staffing model.
