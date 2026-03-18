---
name: reconcile
description: checks and updates documentation, roadmap, plans, status, and other project artifacts so they match the accepted implementation, then prepares the result for handoff or commit preparation without committing by default.
---

# Reconcile

Use this skill to align the surrounding project record with the accepted implementation.

## Start when

- the work has been technically verified
- the user has accepted the result, or acceptance has been explicitly waived when appropriate
- the user has given explicit go-ahead to begin reconciliation

State the stage explicitly: `Current stage: Reconcile`.

## Default workflow

1. Check which project artifacts may now be stale.
2. Update `docs/ARCHITECTURE.md`, relevant `docs/*-SPEC.md`, and `docs/plans/<date>-<work-item>-plan.md` when they should reflect the accepted implementation.
3. Update any other relevant docs, roadmap items, status notes, examples, or comments.
4. Confirm that surrounding artifacts match the accepted implementation.
5. Summarize what changed and what did not need changes.
6. Prepare the result for handoff or commit without committing by default.

## Complete when

- relevant artifacts have been checked
- stale or conflicting artifacts have been updated
- unchanged artifacts were intentionally left alone
- the final result is summarized clearly
- the work is ready for handoff or commit preparation

## Loop back when

- reconciliation exposes an implementation mismatch
- documentation or status updates reveal unresolved scope or behavior gaps
- acceptance assumptions are discovered to be incomplete

## Next stage

This is the final stage for the work loop.

## Guardrails

- Do not treat accepted code as fully complete until surrounding artifacts are checked.
- Always perform reconciliation for non-trivial work, even if no updates are needed.
- Say explicitly when you checked and found nothing to change.
- Prepare for commit when possible, but do not commit by default.
