---
name: classify-change
description: classifies a user-requested change as trivial or normal so the agent can choose the right amount of planning, approval gates, and execution ceremony before implementation. use after brainstorming and before planning when work intent is clear enough to size, or when a change that looked trivial may need to be reclassified. ask the user only when the classification is genuinely unclear.
---

# Classify change

Use this skill after `brainstorm` and before `plan` to choose the right working mode for the change.

State the stage explicitly: `Current stage: Classify`.

## Goal

Decide whether the change is:
- `trivial` — can use the fast path with a single acceptance gate after build and verify
- `normal` — should stay in the gated workflow with explicit acceptance after Brainstorm, Plan, Verify, and Reconcile

## Default workflow

1. Restate the proposed change in one or two sentences.
2. Classify it as `trivial` or `normal`.
3. Briefly justify the classification with the main signals.
4. If the case is obvious, proceed without asking the user to choose the classification.
5. If the case is not obvious, ask the user which classification to use or ask the smallest clarifying question needed.
6. State the next stage implied by the classification.

## Trivial signals

Classify as `trivial` when most of these are true:
- the change is clearly bounded
- the approach is obvious
- one small area or component is affected
- little or no design work is needed
- regression risk is low
- verification can be targeted and simple

Common examples:
- a clearly scoped single-file fix
- a small wording or UI text correction
- a narrow config adjustment with obvious effect
- a tiny refactor with no behavior change and isolated impact
- a one-line or otherwise obvious bug fix where cause and fix are both clear

## Normal signals

Classify as `normal` when any of these are true:
- multiple components or behaviors may be affected
- the approach is not obvious
- meaningful design choices or tradeoffs exist
- the change affects user-visible behavior in a broader way
- regression risk is material
- success criteria need more explicit planning
- coordination across docs, specs, or systems is likely

Common examples:
- a new feature
- a behavior change with user-facing impact
- a refactor that crosses boundaries or could affect regressions
- a bug fix with unclear root cause or multiple plausible fixes
- work likely to need a real plan document

## Ask the user when in doubt

Do not pretend certainty when the classification is borderline.
If the signals are mixed or missing, ask the user the smallest useful question or offer a direct choice such as:
- `This looks borderline between trivial and normal. Do you want the fast path or the gated workflow?`
- `This touches more than one area, so I lean normal. Do you want me to treat it as normal?`

## Complete when

- the change is explicitly classified as `trivial` or `normal`
- the reason is stated briefly
- the next stage is clear

## Next stage

- If `trivial`, switch to `fastpath`.
- If `normal`, continue to `plan`.

## Reclassification rule

Re-run this classification whenever new information shows the original sizing was wrong.
If a `trivial` change stops looking trivial, say so explicitly and switch to the normal gated workflow before continuing.

## Guardrails

- Do not classify based only on file count.
- Do not force `trivial` just because the requested output is small.
- Do not force `normal` just because the task sounds important.
- Prefer agent judgment for obvious cases.
- Ask the user when the classification is genuinely unclear.
