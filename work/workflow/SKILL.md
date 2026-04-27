---
name: workflow
description: staged workflow for non-trivial changes — features, refactors, behavior changes, or non-trivial bug fixes where the cause or approach is not immediately clear. after brainstorming, classify the change as trivial or normal before planning so the right gate pattern is used. supports explicit wrap-up override: when the user says "wrap up", treat it as acceptance and authorization to finish reconcile, commit, and push without additional per-stage pauses unless a stop condition is hit.
---

# Work loop

## When to use this skill

Use for:
- New features or capabilities
- Refactors or restructuring — also load the `refactor` skill, which adds goal-definition and structural verification obligations on top of this loop
- Behavior changes
- Non-trivial bug fixes (root cause unclear, multiple sites affected, or risk of regression)

**Do NOT use for:**
- Trivial single-file edits — use `fastpath` instead
- One-line or obviously isolated bug fixes where the cause and fix are both immediately clear — use `fastpath` instead
- Investigation, exploration, code reading, or research with no immediate intent to change anything
- Answering questions or discussing approaches
- Pure documentation edits with no code impact

**Only activate when the user clearly intends to make a change** to code, configuration, documentation, or project structure. If the request is exploratory or analytical, just respond directly — do not enter this workflow.

For trivial, clearly isolated changes, use `fastpath` instead of this work loop.

**When in doubt**, ask the user: *"Do you want me to start a work loop for this, or just investigate?"*

## Required behavior

- Explicitly state the current stage before substantive work.
- Check entry criteria before starting a stage.
- Check completion criteria before leaving a stage.
- Loop back when later discoveries invalidate earlier work.
- Keep the depth of each stage proportional to the task.
- Use project docs as durable artifacts when appropriate: `docs/ARCHITECTURE.md`, relevant `docs/*-SPEC.md`, and `docs/plans/<date>-<work-item>-plan.md`.
- In `workflow`, stop at each required gate and wait for the user before starting the next gated stage, unless explicit `wrap up` authorization is active.

## Preflight

Before starting new work:
- If the current directory is a git repository, require a clean working tree.
- Treat uncommitted or untracked changes as a stop condition for new work.
- Ask the user to commit, stash, or otherwise clean the repo before entering the loop.

## The loop

1. Brainstorm
2. Classify
3. Plan
4. Build
5. Verify
6. Accept
7. Reconcile

`workflow` uses multiple required user gates for normal work.
User acceptance is required after Brainstorm, after Plan, after Verify, and after Reconcile.
That means classification happens after Brainstorm and before Plan, Plan cannot start until Brainstorm is accepted, Build cannot start until Plan is accepted, Reconcile cannot start until the verified result is accepted, and any commit or push cannot start until Reconcile is accepted.
Use `classify-change` between Brainstorm and Plan to decide whether the change should remain in the normal gated workflow or switch to `fastpath` as a trivial change.
The model may classify obvious cases itself using the skill guidance and examples, but should ask the user when the classification is genuinely unclear.
Do not treat Brainstorm, Plan, or Reconcile as implicit pass-through stages in this mode.

### Wrap-up override

If the user explicitly says `wrap up`, treat it as:
- acceptance of the verified result, and
- authorization to complete remaining follow-through without additional per-stage permission prompts.

With wrap-up active, continue through the remaining needed stages for this task: `accept` (recorded), `reconcile`, `commit`, and `push`.

Still stop and ask the user when any stop condition appears:
- verification/check failures
- unknown or ambiguous push target/branch intent
- protected branch or auth rejection
- unresolved repository state (merge/rebase/cherry-pick/conflicts)
- scope change or new risk requiring a decision

## Stage reporting

State the current stage explicitly at each transition.

Use compact updates such as:
- `Current stage: Brainstorm`
- `Current stage: Classify`
- `Current stage: Plan`
- `Current stage: Build`
- `Current stage: Verify`
- `Current stage: Accept`
- `Current stage: Reconcile`

Also state briefly:
- why you are in this stage
- what must be true to complete it
- what happens next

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
- **the user has approved the direction** (present findings, name the next stage, stop and wait for explicit go-ahead)

### Classify

Start when:
- Brainstorm is complete
- **the user has approved the brainstorm result**
- the direction is clear enough to size as trivial or normal

Complete when:
- the change is classified as `trivial` or `normal`
- the main reasons are stated briefly
- obvious cases have been classified directly by the model
- doubtful cases have been checked with the user before proceeding
- the next stage is clear: `fastpath` for `trivial`, `plan` for `normal`

### Plan

Start when:
- a direction has been chosen
- the change has been classified as `normal`
- **the user has approved the brainstorm result**
- execution still needs scope, steps, assumptions, or validation planning

Complete when:
- the implementation approach is actionable
- scope boundaries are visible
- verification approach is clear enough to build toward
- for non-trivial work, `docs/plans/<date>-<work-item>-plan.md` exists and documents scope, approach, and success criteria
- **the user has approved the plan** (present the full plan, name the next stage, stop and wait for explicit go-ahead)

### Build

Start when:
- **the user has approved the plan**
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
- **the user has explicitly accepted the result**, or explicit `wrap up` authorization is active
- any requested changes are clearly routed back into the loop

### Reconcile

Start when:
- **the user has accepted the result**, or explicit `wrap up` authorization is active

Complete when:
- relevant docs, plans, roadmap, status, and related artifacts have been checked
- `docs/ARCHITECTURE.md`, relevant `docs/*-SPEC.md`, and `docs/plans/<date>-<work-item>-plan.md` have been updated when appropriate
- stale artifacts have been updated
- **the user has approved the reconcile result before any commit or push is prepared, unless explicit `wrap up` authorization is active**
- the final result is summarized and ready for handoff or commit preparation

## Loop-back rules

- Go from Classify to Brainstorm when the intended change is still too unclear to size reliably.
- Go from Plan to Brainstorm when the chosen direction is still unstable.
- Go from Build to Classify when implementation reveals the original sizing was wrong.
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
- Use `classify-change` after Brainstorm and before Plan.
- Let the model classify obvious cases directly, but ask the user when the classification is genuinely unclear.
- For high-stakes or ambiguous decisions, use `ask-user` before locking in a choice.
- When unsure whether this skill applies (e.g. the task might be trivial), ask the user before starting the loop.
