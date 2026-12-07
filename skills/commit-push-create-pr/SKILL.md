---
name: commit-push-create-pr
description: Commit the work, push the branch and open the pull request, in one go — runs the commit-push skill, then the create-pr skill. Use when the user asks to "commit, push and open the PR", "commita, sobe e abre o PR", or wants the work published for review in one step. Never force-pushes.
---

# Commit, Push and Create PR

This is a shortcut: run `commit-push`, then `create-pr`. All the rules live in those two skills.

How to load each one:
- Invoke it if your client can (in Claude Code, the plugin's `commit-push` / `create-pr` skill).
- Otherwise read its `SKILL.md` from the folder next to this skill's folder (`../commit-push/SKILL.md`, `../create-pr/SKILL.md`) and follow it.

## Step 0 — Check a PR is possible

```bash
BRANCH=$(git branch --show-current)
BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
echo "branch=$BRANCH base=$BASE"
```

If `BRANCH` is empty (detached HEAD) or equal to `BASE` (e.g. `main`), **stop before committing**: a PR needs its own branch. Tell the user to create one (e.g. `git switch -c bugfix/DEV-123`) and run this again. Don't commit or push to the base branch as part of this skill.

## Step 1 — Commit and push

Run the `commit-push` skill and follow it exactly. **If it stopped** — a check or hook failed, the push was rejected, something needs the user — **stop here too. Don't open the PR.**

## Step 2 — Create the PR

Only after Step 1 finished cleanly: run the `create-pr` skill and follow it exactly. The branch is already pushed, so its push step has nothing to send; everything else (checks, description, existing-PR check, opening the PR) runs as written.

Report at the end, in one place: the commits made, the branch pushed, and the PR URL (or, if the PR couldn't be opened automatically, the link and description `create-pr` gave).
