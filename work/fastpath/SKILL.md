---
name: fastpath
description: lightweight alternative to workflow for trivial, clearly bounded changes. use when the user explicitly invokes it, or when a change request is obviously small, isolated, and low-risk. only use when the user clearly intends to make a change — do not use for investigation, exploration, or discussion.
---

# fastpath

Use this skill as a lightweight alternative to `workflow` for trivial, clearly bounded changes.

## Start when

- the user has expressed clear intent to make a change, AND
- the user explicitly invokes `fastpath`, OR the change is obviously isolated, low-risk, and simple enough that the full work loop would be unnecessary

## Do not use when

- the request is exploratory, analytical, or investigative with no clear change intent
- the request is ambiguous about whether a change is wanted
- multiple approaches are plausible
- the change affects multiple components or behaviors
- design decisions are required
- the work stops looking trivial during implementation

If any of these appear, stop and switch to `workflow`.

## Operating mode

This skill intentionally compresses the usual workflow stages for trivial work.

The model may do lightweight planning up front or skip explicit planning entirely when the change is obviously trivial.
Use exactly one user acceptance gate in fastpath: after build and verify, before reconcile and any repository follow-through such as commit or push.
Once the user accepts, that acceptance authorizes completion of the entire remaining fast path for the current task without asking for per-step permission.
During this fastpath acceptance gate, interpret clear affirming user replies as approval even when they do not literally say "accepted". Treat replies such as `accepted`, `good - wrap up`, `proceed`, `finish`, `done`, and similar unambiguous affirmations as acceptance for completing the remaining fastpath steps.
Complete reconciliation, update the task or item status in any relevant tracking artifact such as a todo file, perform any intended repository follow-through such as commit and push, and close any active tracker timer that belongs to the task.
If the user does not accept, stop and route the requested changes appropriately.

Only stop after acceptance if the user explicitly asks to review or control the remaining steps separately, or if a new risk, scope change, or decision appears.

## Default workflow

1. Assess fit for fastpath and decide whether lightweight planning is needed.
2. If helpful, make a tiny plan; otherwise proceed directly.
3. Implement the smallest correct change.
4. Verify with the strongest targeted checks available.
5. Summarize what changed and the verification evidence, then ask for the single acceptance gate.
6. If accepted, complete the remaining fast path for the current task without pausing for per-step permission.

## Guardrails

- Do not use this skill for ambiguous, cross-cutting, or design-heavy work.
- Do not skip verification.
- During the fastpath acceptance gate, treat clear affirmations as approval to finish the remaining fastpath steps, but do not infer acceptance from ambiguous acknowledgement-only replies.
- After acceptance, do not leave task status stale in todo files or other tracking artifacts.
- If scope expands or the fix is no longer obvious, switch to `workflow`.
