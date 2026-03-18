---
name: accept
description: obtains or confirms user acceptance, validation, or approval for technically verified work, captures requested changes, and decides whether to proceed to reconciliation or loop back for more work.
---

# Accept

Use this skill to confirm that technically verified work satisfies the user.

## Start when

- technical verification succeeded
- the result can be presented or summarized clearly enough for review

State the stage explicitly: `Current stage: Accept`.

## Default workflow

1. Summarize the verified result in user-facing terms.
2. Highlight anything the user should review closely.
3. Ask for acceptance when it is required.
4. Capture requested changes or approval clearly.
5. Route the work forward or backward based on the response.

Use `ask-user` when explicit acceptance or choice is needed.

## Complete when

- required user acceptance has been obtained, or explicitly waived when appropriate
- requested changes are either incorporated or routed back into the loop
- the result is ready for reconciliation

## Loop back when

- the user requests straightforward changes
- the user changes scope or preferences
- the feedback reveals a deeper misunderstanding of the request

## Next stage

Once the result has been accepted, present the acceptance result, state that the next stage would be `reconcile`, and wait for explicit user go-ahead.

This is the main user-facing validation checkpoint after technical verification.

## Guardrails

- Technical correctness and user acceptance are different checks.
- Do not skip acceptance for user-visible or preference-sensitive work.
- Keep acceptance lightweight when the task does not need deep review, but still state the stage.
- Do not proceed to `reconcile` until required acceptance is satisfied.
