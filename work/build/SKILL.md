---
name: build
description: implements a scoped plan in code or files while staying aligned with the current task, surfacing discoveries, and looping back when the chosen approach no longer fits reality. use when code or files need to change.
---

# Build

Use this skill to implement the current plan in code or files.

## Start when

- there is a plan that is specific enough to execute
- the next implementation steps are clear
- the work can be changed safely enough to move forward

State the stage explicitly: `Current stage: Build`.

## Default workflow

1. Confirm the current implementation step.
2. Make the smallest coherent change that moves the work forward.
3. Keep changes aligned with the approved scope.
4. Update `docs/plans/<date>-<work-item>-plan.md` if implementation materially changes the plan.
5. Update `docs/ARCHITECTURE.md` or relevant `docs/*-SPEC.md` files when the implementation changes architecture or specified behavior.
6. Run immediate sanity checks as needed while building.
7. Surface surprises quickly.
8. Leave the result in a state that can be verified.

## Complete when

- the scoped changes are implemented
- the result is stable enough to validate technically
- meaningful deviations from the plan have been surfaced
- relevant plan, spec, or architecture docs have been updated or explicitly flagged for reconciliation

## Loop back when

- implementation reveals missing plan steps or bad assumptions
- the task expands materially beyond the planned scope
- the underlying direction no longer appears correct

## Next stage

Move directly to `verify` once the changed behavior is ready for technical validation. This is the one normal forward transition the agent may make without stopping for user go-ahead.

**After verify, stop.** Present results to the user and wait for explicit acceptance before committing or pushing anything. Do not treat a passing preflight as permission to commit.

## Guardrails

- Do not silently expand scope.
- Do not keep coding through broken assumptions.
- Do not confuse implementation-time sanity checks with final verification.
- If the plan changes materially, return to `plan` or `brainstorm` before continuing.
- Before editing an existing file, read the relevant section first. Do not assume you know its current content.
- Never run `git commit` or `git push` without explicit user instruction, even after a clean preflight.
