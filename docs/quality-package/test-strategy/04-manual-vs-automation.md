# 04 — Manual vs. Automation

## Automated

- **API:** pytest covers list, create, edit, activate/deactivate, validation, persistence, and sequential overlapping writes.
- **UI:** Playwright covers the specified page-level behaviors, selection, create/edit affordances, and visible action feedback.

## Human review and verification

- Review generated scripts against their approved Given/When/Then scenario before the first run.
- Review human gates defined by the QE plan phases.
- Record automated results per CASE ID; log failures as defects rather than changing the application during a QE run.

The current [dispositions](../dispositions.md) assign CASE IDs to API automation, UI automation, or out of scope. No separate manual-only CASE IDs are currently defined. Any future manual-only verification should be explicitly added to the scenarios and dispositions rather than implied by this strategy.
