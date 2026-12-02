# 07 — Risk-Based Prioritization

Risk ordering reflects the consequence of incorrect employee data and the dependency order of the QE plan. The source documents do not provide likelihood estimates or a numeric scoring model, so this is a qualitative consequence-based order, not a scored risk assessment.

| Priority | Risk if behavior fails | Required evidence | CASEs / phase |
|----------|------------------------|-------------------|---------------|
| 1 — Data integrity | A successful operation is lost, a rejected operation changes data, or a write leaves a corrupt/partial employee record | Verify persisted state after successful writes; unchanged state after rejection; complete record after overlapping writes | CASE-PER-001–005; TEST-006 |
| 2 — Correct targeting and mutation | An operation changes the wrong employee or edits names and status together | Verify selection target in UI; name-only edits; status-only changes; unknown IDs fail without writes | CASE-SEL-001–004, CASE-EDT-001–007, CASE-ACT-001–011; TEST-004/005/007 |
| 3 — Record visibility and identity | Inactive employees disappear, duplicate names collapse, or client input controls identity | Verify all rows/statuses, duplicate records with distinct IDs, ID assignment and retained inactive visibility | CASE-LIST-001/003/005, CASE-CRT-001/004/009, CASE-ACT-002/007; TEST-002/003/005 |
| 4 — Invalid input and outcome communication | Invalid names/status produce writes or users cannot tell whether an action succeeded | Verify validation/no-write and API/UI failure/success feedback | CASE-CRT-002/003/006/008, CASE-EDT-002/007, CASE-ACC-003–006; TEST-003/004/007 |
| 5 — Workflow access and usability contract | A permitted user cannot find/use the supported functions or an in-app role barrier is introduced | Verify single page, empty state/create access, selection, forms, no in-app role UI | CASE-LIST-002/004, CASE-SEL-001–004, CASE-CRT-005, CASE-EDT-008, CASE-ACC-002; TEST-007 |

## Unmeasured risks

Scale, response-time, formal availability, usability-without-training, and organizational data-protection risks remain obligations but cannot be ranked quantitatively with current information. In particular, NFR-2 and NFR-3 need record-count, response-time, and measurement definitions; NFR-7 needs the applicable policy/control set; NFR-8 needs operational availability criteria. These are recorded as waived/unproven in the [traceability matrix](../traceability-matrix.md), not treated as low risk.
