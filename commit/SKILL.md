---
name: commit
description: prepares and creates git commits safely by running required preflight checks, enforcing Conventional Commits formatting, and writing product-facing commit messages that describe user-visible or system behavior changes rather than meta task completion.
---

# Commit

Use this skill to create a git commit.

## Start when

- the user explicitly asks to commit, or
- explicit wrap-up authorization is active for the current task and commit is part of intended follow-through
- implementation and verification are already complete enough to snapshot

## Preflight (must pass before committing)

1. Confirm the current directory is a git repository.
2. Check repository state:
   - no unresolved merge conflicts
   - no ongoing rebase/cherry-pick/merge operation unless the user is intentionally finishing it
3. Confirm there are staged changes to commit.
4. Run the strongest relevant project checks for the staged changes (tests, lint, typecheck, or targeted validation) and require success.
5. If any preflight check fails, stop and report the failure. Do not commit.

## Commit message standard

Follow Conventional Commits v1.0.0:

- Format: `<type>[optional scope]: <description>`
- Common types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `chore`
- Use `!` or a `BREAKING CHANGE:` footer when applicable.
- First line (description) must stay on a single line without line breaks.
- Body should be wrapped at 72 characters.

Message rules:

- Describe the product/system change, not the meta work process.
- Good: `fix(auth): prevent session timeout during oauth callback`
- Bad: `chore: implement requested feedback from review`
- Keep the subject concise, imperative, and specific.
- Add a body when needed to explain why and impact.

## Default workflow

1. Inspect staged diff (`git diff --staged`) to identify the real product change.
2. Choose the Conventional Commit type/scope that best matches behavior impact.
3. Draft a product-facing commit message.
4. Share the proposed message with the user for confirmation when message intent is ambiguous.
5. Create the commit only after preflight passes.
6. Report commit hash and final message.

## Complete when

- all preflight checks passed
- commit was created successfully
- final commit hash and message were reported

## Guardrails

- Never commit when checks fail.
- Never use a meta-task subject (for example, “address review comments”, “complete task”, “apply requested changes”).
- Do not bypass hooks or verification with `--no-verify` unless the user explicitly requests it and acknowledges risk.
