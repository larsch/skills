---
name: plan
description: turns a chosen direction into an actionable implementation plan with scope, ordered steps, affected areas, assumptions, risks, and verification approach. only use when the user has approved a direction and a change is about to be built. do not use for exploration or investigation with no change intent.
---

# Plan

Use this skill to convert a chosen direction into executable work.

## Start when

- the direction is chosen
- the change has been classified as `normal`
- the work now needs scope, steps, assumptions, or validation planning
- design questions need to be settled in a practical way before implementation

State the stage explicitly: `Current stage: Plan`.

## Default workflow

1. Restate the chosen direction.
2. Define the scope and boundaries.
3. Break the work into ordered steps.
4. Identify the affected files, components, systems, and docs.
5. Note assumptions, risks, and dependencies.
6. Decide how the work will be verified.
7. For non-trivial work, create or update `docs/plans/<date>-<work-item>-plan.md` with scope, approach, success criteria, steps, risks or assumptions, and verification.

## Complete when

- the implementation steps are clear
- scope boundaries are visible
- important assumptions and risks are named
- verification is planned well enough to build toward
- for non-trivial work, `docs/plans/<date>-<work-item>-plan.md` exists and captures scope, approach, and success criteria
- the work can be built without inventing the whole approach mid-stream

## Loop back when

- the chosen direction is still unstable
- key constraints are still unknown
- implementation discoveries show that the plan no longer fits reality

## Next stage

Once the next implementation steps are clear enough to execute, present the plan result, state that the next stage would be `build`, and wait for explicit user go-ahead.

## Guardrails

- Keep design inside planning; do not split them into separate phases.
- Plan proportionally to the size and risk of the task.
- Do not create ceremony for small tasks.
- Do not skip verification planning.
- If scope is revised after the plan doc is written, update the doc before leaving this stage. A stale plan doc is a broken gate.
