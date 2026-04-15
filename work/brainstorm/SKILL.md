---
name: brainstorm
description: clarifies ambiguous change requests before implementation by identifying intent, constraints, success criteria, unknowns, and plausible approaches. only use when the user clearly intends to make a change but the direction is not yet specific enough to plan. do not use for investigation, exploration, or discussion with no change intent.
---

# Brainstorm

Use this skill to turn an unclear request into a direction that is specific enough to plan.

State the stage explicitly: `Current stage: Brainstorm`.

## Hard gate

Do NOT invoke any implementation skill, write any code, or take any implementation action until you have presented a complete direction and the user has explicitly approved it.

## Default workflow

Work through these steps in order. Do not skip steps or combine them prematurely.

### 1. Explore context

Check relevant project files (`docs/ARCHITECTURE.md`, spec files, recent code) before asking anything. Form a working hypothesis about what the user wants.

### 2. Scope check

Before diving into details, assess scale. If the request spans multiple independent subsystems or would realistically require several planning cycles, flag this immediately:
- Describe the sub-projects and how they relate.
- Ask the user which sub-project to address first.
- Brainstorm only that scoped piece through the rest of this workflow.

### 3. Ask clarifying questions — one at a time

Ask one question per message. Do not bundle questions.

Focus on uncovering:
- **Purpose** — what problem does this solve, for whom?
- **Constraints** — technical, time, compatibility, or team limits.
- **Success criteria** — how will we know it worked?
- **Edge cases** — failure modes, empty states, scale limits.

After each answer, decide: do you need another question, or is the picture complete enough to propose approaches?

Keep looping until you can answer all of the above confidently. Prefer multiple-choice questions when a set of likely answers exists.

### 4. Propose 2–3 approaches

Once the picture is complete, present 2–3 distinct approaches with:
- A short name and summary for each.
- Key trade-offs (complexity, speed, risk, reversibility).
- Your recommendation and the reasoning behind it.

Lead with the recommended option.

### 5. Present the design in sections

Present the chosen direction (or the user-selected one) in sections. After each section, ask "Does this look right so far?" before continuing. Sections to cover (scaled to complexity):

1. **Goal and scope** — what is being built and what is explicitly out of scope.
2. **Architecture / approach** — components, data flow, key decisions.
3. **Success criteria** — how to verify the work is done.
4. **Risks and mitigations** — what could go wrong; how to handle it.

For simple work, a few sentences per section is sufficient.

### 6. Self-review before final approval

Before asking the user to approve the full direction, check it yourself:
- Any contradictions between sections?
- Any requirements that could be interpreted two ways? Pick one and make it explicit.
- Is the scope small enough for a single planning cycle? If not, decompose.
- Are success criteria concrete enough to judge later?

Fix issues inline, then present the consolidated direction.

### 7. Ask for approval

Present the complete direction summary and ask: **"Is this good enough to move to planning?"**

Wait for explicit approval before proceeding.

## Complete when

- The goal is clear.
- Important constraints are understood.
- Success criteria are concrete enough to judge later.
- The user has approved the direction.

## Loop back when

- A new answer invalidates an earlier assumption — return to step 3.
- The chosen approach turns out to be infeasible during planning — return to step 4.
- Acceptance feedback reveals a mismatch in user intent — return to the appropriate step.

## Next stage

After approval, state that the next stage is `classify-change` and wait for explicit user go-ahead.

## Guardrails

- Do not over-design simple work. Short answers are fine for small tasks.
- Do not force multiple options when one obvious direction exists.
- Never bundle multiple questions into one message.
- Do not start building from assumptions that have not been checked.
- Do not ask about things you can discover by reading project files.
