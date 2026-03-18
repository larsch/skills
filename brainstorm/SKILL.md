---
name: brainstorm
description: clarifies requests before implementation by identifying intent, constraints, success criteria, unknowns, and plausible approaches. use when requirements are ambiguous or the direction is not yet specific enough to plan confidently.
---

# Brainstorm

Use this skill to turn an unclear request into a direction that is specific enough to plan.

## Start when

- the request is still fuzzy
- success criteria are unclear
- constraints or risks are missing
- multiple plausible directions exist

State the stage explicitly: `Current stage: Brainstorm`.

## Default workflow

1. Inspect the relevant project context, including `docs/ARCHITECTURE.md` and relevant `docs/*-SPEC.md` files when they may constrain the work.
2. Clarify the request only as much as needed.
3. Identify constraints, risks, and success criteria.
4. Call out important unknowns or edge cases.
5. Compare plausible approaches when that comparison matters.
6. Recommend one direction.

Use `ask-user` for high-stakes decisions, irreversible changes, or preference-dependent trade-offs.

## Complete when

- the goal is clear
- important constraints are understood
- success criteria are concrete enough to judge later
- a direction exists that is specific enough to plan

## Loop back when

- new information invalidates the chosen direction
- acceptance feedback reveals a mismatch in user intent
- planning exposes unresolved ambiguity

## Next stage

Once the direction is stable enough to turn into executable work, present the brainstorm result, state that the next stage would be `plan`, and wait for explicit user go-ahead.

## Guardrails

- Do not over-design simple work.
- Do not force multiple options when one obvious direction is sufficient.
- Ask only the questions needed to choose a direction.
- Do not start building from assumptions that have not been checked.
