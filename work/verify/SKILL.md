---
name: verify
description: checks whether built work satisfies the request using the strongest relevant tests, lint, typechecks, or manual validation available. use after implementation and before user acceptance or final reconciliation.
---

# Verify

Use this skill to establish technical confidence in built work.

## Start when

- implementation is complete enough to validate
- changed behavior can be checked directly
- the result is stable enough for technical review

State the stage explicitly: `Current stage: Verify`.

## Default workflow

1. Choose the strongest relevant checks available.
2. Start with targeted checks for the changed behavior.
3. Add broader tests, lint, or typechecks when justified by risk and project norms.
4. Use manual validation when automation is unavailable.
5. Record the evidence clearly.
6. Update `docs/plans/<date>-<work-item>-plan.md` with the verification outcome when that plan file exists.
7. Decide whether the work is ready for acceptance or needs another loop.

## Complete when

- the changed behavior has actually been checked
- there is technical evidence, not just assertion
- failures are understood well enough to route the work correctly
- the result is ready for `accept`

## Loop back when

- technical checks fail and the fixes are local
- failures show the implementation does not match the plan
- failures show the plan or approach is weak

## Next stage

Move directly to `accept` once technical verification succeeds. This is a normal forward transition the agent may make without stopping for user go-ahead.

## Guardrails

- Verification is required for non-trivial work.
- Prefer evidence over confidence.
- If no automation exists, say exactly what was checked manually.
- Do not treat successful build steps as a substitute for verification.
