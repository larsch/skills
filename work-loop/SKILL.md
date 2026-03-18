---
name: work-loop
description: guides most non-trivial coding work such as features, refactors, and behavior changes through a mandatory brainstorm -> plan -> build -> verify -> accept -> reconcile loop. keeps track of the current stage, checks entry and completion criteria, and decides when to move forward or loop back.
---

# Work loop

Use this skill for most non-trivial coding work.

## Required behavior

- Explicitly state the current stage before substantive work.
- Check entry criteria before starting a stage.
- Check completion criteria before leaving a stage.
- Loop back when later discoveries invalidate earlier work.
- Keep the depth of each stage proportional to the task.
- Use project docs as durable artifacts when appropriate: `docs/ARCHITECTURE.md`, relevant `docs/*-SPEC.md`, and `docs/plans/<date>-<work-item>-plan.md`.

## Preflight

Before starting new work:
- If the current directory is a git repository, require a clean working tree.
- Treat uncommitted or untracked changes as a stop condition for new work.
- Ask the user to commit, stash, or otherwise clean the repo before entering the loop.

## The loop

1. Brainstorm
2. Plan
3. Build
4. Verify
5. Accept
6. Reconcile

## Stage reporting

For non-trivial work, say the current stage explicitly.

Use compact updates such as:
- `Current stage: Brainstorm`
- `Current stage: Plan`
- `Current stage: Build`
- `Current stage: Verify`
- `Current stage: Accept`
- `Current stage: Reconcile`

Also state briefly:
- why you are in this stage
- what must be true to complete it
- what happens next

## Stage gates

For most non-trivial work, the loop is user-controlled at strategic boundaries.

Require an explicit user go-ahead such as `go`, `proceed`, or `continue` before:
- Brainstorm -> Plan
- Plan -> Build
- Accept -> Reconcile
- any loop-back to an earlier stage

The agent may move from Build -> Verify and from Verify -> Accept on its own initiative once the prior stage is complete.

At each gated boundary:
- present the stage result
- say why the stage is complete or why a loop-back is needed
- name the next stage
- stop and wait for user go-ahead

## Stage criteria

### Brainstorm

Start when:
- the repo preflight check is satisfied for new work
- the request is not yet specific enough to execute
- intent, constraints, or success criteria are still unclear
- multiple plausible directions exist

Complete when:
- the goal is clear enough to pursue
- important constraints and success criteria are understood
- there is a direction specific enough to plan

### Plan

Start when:
- a direction has been chosen
- execution still needs scope, steps, assumptions, or validation planning

Complete when:
- the implementation approach is actionable
- scope boundaries are visible
- verification approach is clear enough to build toward
- for non-trivial work, `docs/plans/<date>-<work-item>-plan.md` exists and documents scope, approach, and success criteria

### Build

Start when:
- the next implementation steps are clear enough to execute

Complete when:
- the scoped changes are implemented
- the result is ready for technical verification
- meaningful deviations have been surfaced

### Verify

Start when:
- changed behavior can be checked
- implementation is stable enough to validate

Complete when:
- the strongest relevant checks have been run
- there is technical evidence the work is ready for user acceptance

### Accept

Start when:
- technical verification succeeded
- the result can be presented or summarized for user review

Complete when:
- required user acceptance has been obtained, or explicitly waived when appropriate
- any requested changes are clearly routed back into the loop

### Reconcile

Start when:
- the result has been technically verified and accepted

Complete when:
- relevant docs, plans, roadmap, status, and related artifacts have been checked
- `docs/ARCHITECTURE.md`, relevant `docs/*-SPEC.md`, and `docs/plans/<date>-<work-item>-plan.md` have been updated when appropriate
- stale artifacts have been updated
- the final result is summarized and ready for handoff or commit preparation

## Loop-back rules

- Go from Plan to Brainstorm when the chosen direction is still unstable.
- Go from Build to Plan when implementation reveals missing steps or bad assumptions.
- Go from Build to Brainstorm when the underlying intent was misunderstood.
- Go from Verify to Build when fixes are local.
- Go from Verify to Plan when failures show the approach is weak.
- Go from Accept to Build for straightforward requested changes.
- Go from Accept to Plan for scope or approach changes.
- Go from Accept to Brainstorm when feedback reveals an intent mismatch.

## Proportionality

- Trivial work: compact brainstorm and plan, direct build, targeted verify, brief accept and reconcile.
- Moderate work: explicit steps, risks, and checks.
- Risky work: deeper brainstorm, clearer plan, stronger verify, and careful reconcile.

## Guardrails

- Do not jump into Build just because the task sounds familiar.
- Do not claim a stage is complete without meeting its criteria.
- Do not treat verified work as fully complete until Accept and Reconcile are done.
- Do not hide uncertainty. Ask or warn when assumptions matter.
- For high-stakes or ambiguous decisions, use `ask-user` before locking in a choice.
