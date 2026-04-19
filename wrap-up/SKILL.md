---
name: wrap-up
description: finalizes already-built work when the user explicitly says "wrap up" by treating that phrase as acceptance and authorization to run remaining follow-through (reconcile, commit, push) without additional per-step permission prompts unless a stop condition appears.
---

# Wrap-up

Use this skill when the user explicitly asks to wrap up completed work.

## Start when

- the user explicitly says `wrap up`
- implementation is complete enough to finalize
- verification evidence exists or can be run now

State the stage explicitly: `Current stage: Wrap-up`.

## What `wrap up` means

Treat explicit `wrap up` as:
- acceptance of the current verified result, and
- authorization to run remaining follow-through for this task without extra per-step permission prompts.

Remaining follow-through includes:
- reconcile
- commit (after commit preflight passes)
- push (when a target remote/branch is known and allowed)

## Default workflow

1. Confirm the wrap-up trigger and summarize intended finish actions.
2. Ensure verification is present; run strongest relevant checks if needed.
3. If checks fail, attempt limited self-heal for trivial, local issues caused by current work:
   - formatting or import-order drift
   - lint violations with straightforward fixes
   - regressed unit tests consistent with the implemented change
   Re-run checks after each fix and continue when green.
4. Run reconcile updates (or explicitly confirm no updates were needed).
5. Prepare commit:
   - stage intended files
   - run commit preflight checks
   - create a Conventional Commit message
   - create commit
6. Push commit to the intended remote/branch.
7. Report final outcome: checks, reconciliation status, commit hash/message, pushed ref.

## Stop conditions (must pause)

Pause and ask the user before continuing if any of these occur:
- verification or preflight failures that are non-trivial, unexpected, or not clearly explained by current work
- unresolved repo state (merge/rebase/cherry-pick/conflicts)
- ambiguous commit intent requiring a choice
- unknown push target or branch intent
- protected branch, policy, or auth rejection
- scope change or new risk requiring a decision

## Complete when

- verification is successful (including after any trivial self-heal fixes)
- reconciliation is done (or intentionally not needed and stated)
- commit is created successfully
- push succeeded (or failure is reported with next action)
- final summary is provided

## Guardrails

- Do not infer `wrap up` from vague acknowledgements.
- Do not skip verification or commit preflight checks.
- Keep self-heal fixes minimal and in-scope; do not perform exploratory refactors during wrap-up.
- Do not force push unless the user explicitly requested it.
- If push is not possible, stop with clear recovery options.
