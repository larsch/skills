---
name: gitea-cli
description: uses the `tea` command line tool to interact with Gitea for authentication, repository inspection, issues, pull requests, and lightweight project automation. use when a user asks to work with gitea from terminal, script routine gitea actions, or troubleshoot `tea` usage and login context.
---

# Gitea CLI (`tea`)

Use this skill to perform Gitea operations with the `tea` CLI.

## Dependencies and assumptions

- `tea` is installed and available in `PATH`.
- The target Gitea instance is reachable from the current environment.
- A valid login context exists (token or interactive login).

If any dependency is missing, stop and report exactly what is missing.

## Default workflow

1. Confirm target context: host, owner/org, repository, and intent.
2. Check auth and active login context.
3. Run the smallest command that proves context is correct.
4. Execute the requested action.
5. Show concise result evidence (IDs, URLs, status).
6. If automating, provide copy-paste-safe commands with placeholders.

## Core command patterns

Use `tea help` and subcommand help before guessing flags.

```bash
# check install and version
tea --version

# list configured logins / select context
tea login list

# add or update login (interactive when possible)
tea login add

# inspect current user/context
tea whoami

# repo operations
tea repos ls
tea repo view <owner>/<repo>

# issues
tea issues ls --repo <owner>/<repo>
tea issues create --repo <owner>/<repo> --title "..." --body "..."
tea issues view <number> --repo <owner>/<repo>

# pull requests
tea prs ls --repo <owner>/<repo>
tea pr view <number> --repo <owner>/<repo>
tea pr create --repo <owner>/<repo> --title "..." --description "..."
```

Prefer explicit `--repo <owner>/<repo>` when working across multiple repositories.

## Safety rules

- Never assume login target; verify with `tea login list` or `tea whoami`.
- Avoid destructive actions unless explicitly requested.
- For write operations, echo the exact target repo and object before running.
- Capture and report stderr clearly when `tea` fails.
- If command support differs by `tea` version, report the version and adapt.

## Troubleshooting checklist

1. `tea --version`
2. `tea login list`
3. `tea whoami`
4. Re-run with the correct login context and explicit `--repo`.
5. If auth fails, refresh token/login and retry.

## Completion criteria

- Requested Gitea action completed (or blocked with a clear reason).
- Output includes enough evidence for the user to verify the result.
- Any reusable command sequence is shared in a safe, parameterized form.
