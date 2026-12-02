# 07 — Risk-Based Prioritization

Prioritize failures that could lose or misrepresent employee data:

1. Successful writes persist, rejected writes do not persist, and records are not corrupted (NFR-4, NFR-5).
2. Name validation, assigned identity, and status changes preserve the specified data (BR-1–BR-8).
3. Active and Inactive employees remain visible, selectable, and correctly represented.
4. Users receive the defined success or failure feedback.
5. Page structure and affordances support the specified workflow without adding out-of-scope features.

The [QE plan](../qe-plan.md) sequences API behavior before persistence/concurrency and UI verification. No numeric likelihood/impact scoring is defined by the source documents; do not invent one.
