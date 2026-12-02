# 03 — Test Case Types

The [traceability matrix](../traceability-matrix.md) records positive, negative, edge, and alternate coverage for each in-scope FR and AC, or documents why a type does not apply or is waived. These types describe test intent; they do not prescribe separate scripts when one CASE provides valid evidence for more than one trace.

| Type | Applied to this product | Example coverage |
|------|-------------------------|------------------|
| Positive | Required operation succeeds and produces the specified response and state | Create returns an Active employee with assigned ID; deactivate keeps the row visible |
| Negative | Invalid or unsupported operation is rejected without the prohibited state change | Missing/blank name rejected; unknown employee ID fails without a write |
| Edge | Boundary or unusual state in the defined contract | Empty store, spaces-only name, repeated status change, Inactive selection |
| Alternate | Another supported path or representation reaches the correct outcome | Partial edit; optional API create status; page workflow versus API contract |

## CASE authoring rules

- Assign a unique CASE ID and one primary type to each scenario; label a secondary type only when it materially improves traceability.
- Write preconditions, action, and observable result in Given/When/Then form.
- State the persistence/list invariant in the Then clause when the requirement is about no write, retained visibility, or durable success.
- Trace requirement-origin cases to their source IDs. Mark design-only cases `design-delta`, cite the design source, and keep them separate from requirement statements.
- Do not manufacture a negative case for behavior the source documents do not define. Record the missing expected behavior in the [gaps log](../requirements-gaps.md).
- Keep API contract cases and browser-visible cases distinct where their observables differ; for example, empty API array versus the UI empty state.

The canonical CASE definitions are in [scenarios/](../scenarios/) and [nfr-scenarios/](../nfr-scenarios/). The [integration and edge index](../integration-edge-scenarios.md) points to design-derived/cross-component cases without duplicating their definitions.
