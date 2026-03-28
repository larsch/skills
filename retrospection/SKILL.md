---
name: retrospection
description: reflects informally on what went wrong in an agent session, identifies likely misunderstandings and missing information, and suggests small practical mitigations across skills, AGENTS.md guidance, and tool usage to reduce repeated mistakes.
---

# Retrospection

Use this skill after a confusing, failed, or frustrating session when the goal is to learn quickly and reduce repeat mistakes.

Keep the tone informal and practical. Do not run a heavy postmortem unless the user asks.

## Default flow

1. Restate what seemed to go wrong in plain language.
2. Point to the likely reason(s):
   - missing or ambiguous user context
   - weak or misleading skill instructions
   - AGENTS.md gap or unclear guardrail
   - unexpected tool behavior
3. Suggest small mitigations that are easy to apply now.
4. Prioritize the top 1–3 changes with best effort-to-impact ratio.

## Output format

- **What seemed off**
- **Why it likely happened**
- **How to reduce recurrence** (3–5 concrete bullets)

## Guardrails

- Prefer evidence from the session; label guesses as guesses.
- Focus on behavior and process, not blame.
- Prefer small edits and habits over large redesigns.
- If details are missing, make explicit assumptions and continue.

## Quick mitigation ideas

- Add one trigger phrase or guardrail sentence to the relevant skill.
- Add one escalation/checkpoint rule to `AGENTS.md`.
- Add one tool sanity check before relying on a result.
- Ask one early alignment question when ambiguity is high.
