---
name: gitea-cli
description: uses the `tea` command line tool to interact with Gitea for authentication, repository inspection, issues, pull requests, and lightweight project automation. use when a user asks to work with gitea from terminal, script routine gitea actions, or troubleshoot `tea` usage and login context.
---

# Gitea CLI (`tea`)

Use this skill to perform Gitea operations with the `tea` CLI.

## Dependencies and assumptions

- `tea` is installed and available in `PATH`.
- The target Gitea instance is reachable from the current environment.
- A valid `tea` login named `tau` exists and is usable.

If any dependency is missing, stop and report exactly what is missing.

## Required login context

Always use the `tau` login explicitly for commands that support login selection.

- Use `--login tau` on all relevant `tea` commands.
- Do not rely on whichever login is currently active.
- If `tau` does not exist or is broken, stop, report, and fix auth before continuing.

## Default workflow

1. Confirm target context: host, owner/org, repository, and intent.
2. Verify `tau` login exists and auth works.
3. Run the smallest command that proves context is correct.
4. Execute the requested action.
5. Show concise result evidence (IDs, URLs, status).
6. If automating, provide copy-paste-safe commands with placeholders.

## Core command patterns

Run `tea help` or `tea <subcommand> --help` before guessing flags — this
version of `tea` differs from docs in several places.

```bash
# check install and version
tea --version

# list configured logins / confirm tau exists
tea login list

# add or update login (interactive when possible)
tea login add

# NOTE: tea whoami does NOT support --login; it shows whichever login is active
tea whoami

# repo operations
tea repos ls --login tau
tea repo view <owner>/<repo> --login tau

# issues — list
tea issues ls --repo <owner>/<repo> --login tau

# issues — view a single issue (pass index as positional arg, not a subcommand)
tea issues <number> --repo <owner>/<repo> --login tau

# issues — view with comments
tea issues <number> --repo <owner>/<repo> --login tau --comments

# issues — create
# flag is --description / -d  (NOT --body)
tea issues create --repo <owner>/<repo> --login tau \
  --title "Short title" \
  --description "Full description text"

# issues — add a comment (subcommand is `tea comment`, NOT `tea issues comment`)
# body is a positional argument, NOT a flag
tea comment <number> "Comment body text" \
  --repo <owner>/<repo> --login tau

# pull requests
tea prs ls --repo <owner>/<repo> --login tau
tea pr view <number> --repo <owner>/<repo> --login tau
tea pr create --repo <owner>/<repo> --login tau \
  --title "..." --description "..."
```

Prefer explicit `--repo <owner>/<repo>` when working across multiple repositories.

## Safety rules

- Never assume login target; verify with `tea login list` and `tea whoami --login tau`.
- Always pass `--login tau` for supported commands.
- Avoid destructive actions unless explicitly requested.
- For write operations, echo the exact target repo and object before running.
- Capture and report stderr clearly when `tea` fails.
- If command support differs by `tea` version, report the version and adapt.

## Troubleshooting checklist

1. `tea --version`
2. `tea login list` (confirm `tau` exists)
3. `tea whoami` (note: no `--login` flag supported)
4. Re-run with `--login tau` and explicit `--repo`.
5. If auth fails, refresh `tau` token/login and retry.
6. When a flag is rejected, run `tea <subcommand> --help` to see the exact flag names — they often differ from docs.

## Completion criteria

- Requested Gitea action completed (or blocked with a clear reason).
- Output includes enough evidence for the user to verify the result.
- Any reusable command sequence is shared in a safe, parameterized form using `--login tau`.
