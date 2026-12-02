# 03 — Test Case Types

Each applicable in-scope requirement is considered for these case types. The sibling [traceability matrix](../traceability-matrix.md) records the CASE IDs or a reason when a type is not applicable or is waived.

| Type | Intent |
|------|--------|
| Positive | Verify expected behavior for valid, ordinary use |
| Negative | Verify invalid or unsupported input is rejected without unintended changes |
| Edge | Verify boundaries, unusual states, or design-derived constraints |
| Alternate | Verify another valid path or outcome, including cross-component behavior |

Case types are assigned per scenario. A scenario may exercise more than one observable, but coverage accounting is explicit in the matrix.
