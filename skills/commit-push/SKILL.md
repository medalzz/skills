---
name: commit-push
description: Commit the work with the commit skill, then push the branch. Use when the user asks to "commit and push", "commita e sobe", "push this", or wants the work committed and published in one go. Never force-pushes.
---

# Commit and Push

This is a shortcut: commit with the `commit` skill, then push.

## Step 1 — Commit

Run the `commit` skill and follow it exactly — grouping, checks, message format, limits.
- Invoke it if your client can (in Claude Code, the plugin's `commit` skill); otherwise read `../commit/SKILL.md` — the `commit` folder next to this skill's folder — and follow it.
- Its "No push" limit covers the commit step only; this skill adds the push after it.
- **If the commit step stopped** (a check failed, a hook failed, something needs the user), **stop here too. Don't push.**
- Nothing to commit is fine: go on and push any commits that aren't on the remote yet.

## Step 2 — Before pushing

```bash
BRANCH=$(git branch --show-current)
BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
git fetch origin -q
git log --oneline "@{u}..HEAD" 2>/dev/null || git log --oneline "origin/$BASE..HEAD"
```

- **Detached HEAD** (`BRANCH` empty): stop — there's no branch to push.
- **Nothing to push**: say so and stop.
- **On the base branch itself** (`BRANCH` = `BASE`, e.g. `main`): pushing publishes straight to it. Do it only if the user asked to push to that branch; otherwise ask first.
- **Secrets in commits that weren't checked**: the push publishes every commit in the list above, including ones made earlier without the `commit` skill. Scan them (`git log -p "@{u}..HEAD"`, or `"origin/$BASE..HEAD"` for a new branch) for passwords, keys, tokens and credential strings. If you find one, stop: once pushed it stays exposed even if removed later.

## Step 3 — Push

```bash
git push -u origin "$BRANCH"
```

- **Rejected** (the remote has commits you don't have): stop and report. Don't pull, rebase or merge on your own, and **never force-push**.
- **A pre-push hook fails**: report its output and stop. Never `--no-verify`.

Report: the commits made (from the `commit` skill's report), the branch pushed and where (`origin/<branch>`), and how many commits went up. If the branch is new, mention that `create-pr` can open the PR.

## Limits

- **Never force-push** (`--force`, `--force-with-lease`, `+branch`).
- **No `--no-verify`.**
- **No pull, rebase or merge** to make a push go through.
- **No push if the commit step stopped.**
