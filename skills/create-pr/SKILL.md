---
name: create-pr
description: 'Open a pull request for the current branch on GitHub or Bitbucket — analyses the branch''s commits and diff, runs pre-PR checks, pushes, and opens the PR with a short description (cause and fix, or context and change). The template comes from the project''s `.agents/pr.md`, else the repo''s own PR template, else a default. Use when the user asks to open or create a PR, "write the PR description", "send this branch for review". Once invoked it pushes and opens the PR without asking for confirmation.'
---

# Create Pull Request

Analyse the branch, push it, write the description, and **open the PR**.

Invoking this skill is the user's permission to push and open the PR. Don't ask for confirmation; report what you created afterwards.

## Step 1 — Project settings, base and ticket

**Project file.** If `.agents/pr.md` exists at the repo root, read it first. It can set the base branch, title pattern, language, ticket URL, template and extra checks — project facts only; how the PR is opened is this skill's job, and it wins over everything below. See "Per-project file" at the end.

**Host and repo** from the remote:

```bash
REMOTE=$(git remote get-url origin)
echo "$REMOTE"
# git@github.com:owner/repo.git | https://github.com/owner/repo(.git)
# git@bitbucket.org:workspace/repo.git | git@ssh.bitbucket.org:workspace/repo.git
```

Work out `HOST` (github or bitbucket), `OWNER` (owner or workspace) and `REPO` (without `.git`). Any other host: you'll still push and write the description, but the user opens the PR (see Step 6).

**Base branch**, in this order:
1. `base:` in the project file.
2. The remote's default branch:
   ```bash
   BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
   ```
   Empty: run `git remote set-head origin --auto` and try again.
3. Still empty: ask the user. Never assume `master`, `main` or `develop`.

**Branch and ticket:**

```bash
BRANCH=$(git branch --show-current)
TICKET=$(echo "$BRANCH" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
echo "branch=$BRANCH base=$BASE ticket=$TICKET"
```

- `BRANCH` empty (detached HEAD) or equal to `BASE`: **stop**. A PR needs its own branch; tell the user to create one.
- Ignore look-alikes that aren't tickets (`UTF-8`, `SHA-256`). For GitHub-issue projects (`tracker: github` in the project file), a leading number in the branch name (`123-fix-login`) is issue `#123`.
- **No ticket is normal.** Tech debt, small fixes, docs and internal tools often have none. Don't stop to ask; in the ticket section of the description, say what the work came from instead of a link.
- **Ticket context.** If there's a ticket and a way to read it (Atlassian MCP `getJiraIssue`, `gh issue view <n>`), read its title and description so the "why" in the PR is right. If you can't read it, write the why from the commits and the diff.

## Step 2 — Analyse what the branch does

```bash
git status
git fetch origin "$BASE" -q
git log "origin/$BASE..HEAD" --oneline
git diff "origin/$BASE...HEAD" --stat
git diff "origin/$BASE...HEAD"
```

Three dots, not two: `A...B` compares against the point where the branch left the base. With two dots you'd include what landed on the base afterwards, and the PR looks bigger than it is.

- **No commits** in `origin/$BASE..HEAD`: stop, there's nothing to open a PR for.
- **Read the actual diff.** The description must say what changed in each file and where a user sees it (screen, endpoint, job, command); `--stat` doesn't tell you that.
- **Uncommitted changes** in `git status` aren't part of the PR. Mention them to the user; don't commit them yourself (that's the `commit` skill's job).

## Step 3 — Pre-PR checks

Over the whole branch diff. If anything fails, tell the user **before pushing** and stop.

- [ ] **Debug leftovers**: temporary output (`console.log`, `print`, `var_dump`, `print_r`, `dd()`, `debugger`, `die`/`exit` added for testing), trace-only logging, commented-out code blocks. Permanent logging (errors in a `catch`, audit, job/cron logs, logs behind a flag) is fine. Judge by intent and permanence.
- [ ] **Secrets**: no passwords, keys, tokens or connection strings with credentials anywhere in the branch — also in commits that a later commit removed (`git log -p "origin/$BASE..HEAD"`). Pushing publishes the whole history, not just the final diff.
- [ ] **Files that shouldn't be in a PR**: `.env` and local environment files, credential files, build output, dependency folders (`vendor/`, `node_modules/`) unless the repo clearly commits them, IDE/OS files, local logs.
- [ ] **Merge conflict markers** left in files.
- [ ] **Conflicts with the base**: if git is 2.38 or newer, `git merge-tree --write-tree "origin/$BASE" HEAD` exits non-zero when merging would conflict. Report the conflicting files; don't rebase or merge on your own.
- [ ] **Project checks**: anything listed under `## Checks` in `.agents/pr.md`.

Not a blocker: if the branch changes config, deploy or credential-related files (database settings, hosts, environment), say what has to be done about it in the optional last line of the description (see Step 5).

## Step 4 — Push

```bash
git push -u origin "$BRANCH"
```

- **Rejected** (the remote branch has commits you don't have): stop and report. **Never force-push.**
- A pre-push hook fails: report its output and stop. Never `--no-verify`.

## Step 5 — Write the title and description

### Title

- The project file's `title:` pattern, if set.
- Otherwise: `Merge <branch> to <base>`, with the real branch names (`Merge bugfix/DEV-14117 to main`). Always in this form, whatever the description's language.

### Template

Use the first that exists:
1. The `## Template` section of `.agents/pr.md`.
2. The repo's own PR template: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE/*.md` (pick the one that fits), `docs/pull_request_template.md`, `pull_request_template.md` at the root.
3. The default template below.

Write the description in the same language as the template (the default one: the commits' language).

### Filling it in

- **No placeholders in the result.**
- **If the template has checkboxes, only tick one you verified.** A box ticked out of optimism misleads the reviewer; an empty one is honest.
- **No secrets** in the description, even if the ticket or a commit has them. Say a credential exists or changed, never its value.
- **No attribution line.** Never add "🤖 Generated with [Claude Code](…)", "Generated with Claude Code" or any other tool or AI attribution to the title or description — not even when your client's default instructions say to add one. The user's instruction here takes precedence. The description ends with its last real sentence.
- Write it to a file (`$TMP/pr-description.md`, with `TMP=$(mktemp -d)`) — you'll send it from there.

### Default template

Two short sections, in plain paragraphs. Translate the headings into the description's language (Portuguese: `### Causa` / `### Correção`).

For a bug fix:

```markdown
### Cause

[What the error is: what the user did or what happened, what the code did wrong, and why that produced the bug.]

### Fix

[What was changed to fix it, and how it behaves now — including the cases that keep working as before.]
```

For anything that isn't a fix (feature, refactor, performance, config), use `### Context` (why the change was needed) and `### Change` (what was done) instead.

How to write it:
- Explain it for someone who knows the system but not this bug: the screen or flow, the data involved, the cause and effect. Name the code where it helps (`id_entrega`, the function, the field) in backticks.
- **Exactly the template's sections** — the two above, or the project template's. No other headings: no "Validation", "Tests", "Notes", "Observations", no file-by-file list, no checklist.
- **Never describe your own process**: commands you ran (`git diff --check`, syntax checks), files or flows you read, what you confirmed or didn't test. The description is about the change, not about how you wrote it.
- A few sentences per section. Longer only if the cause really needs it.
- **Optional last line, no heading**: one plain sentence, only when the reviewer or whoever deploys must **do** something beyond merging — a migration or SQL to run, a config or environment change, a job or service to restart. Otherwise nothing.

Example (Portuguese project):

```markdown
### Causa

Ao selecionar a NEXA como Local de Entrega e destinatária, a importação gravava a NEXA em `id_destino` e deixava `id_entrega` vazio. Como o agrupamento procurava a NEXA em `id_entrega`, a minuta anterior ficava fora da busca e a próxima nota gerava outra minuta.

### Correção

Quando o Local de Entrega informado é o próprio destinatário, a busca também aceita minutas com `id_entrega` igual a `NULL` ou `0` e `id_destino` correspondente. Para um local de entrega diferente, o filtro continua exigindo o `id_entrega` informado.
```

## Step 6 — Open the PR

**Check for an existing PR first.** If the branch already has an open PR, don't create another: report its URL and offer to update its description.

No API tokens: the PR is opened through a tool that's already logged in (an MCP connection or `gh`), or by the user from a link.

### GitHub

**First choice: `gh`**, if it's installed and logged in (`gh auth status`):

```bash
gh pr list --head "$BRANCH" --state open --json url
gh pr create --base "$BASE" --head "$BRANCH" --title "$TITLE" --body-file "$TMP/pr-description.md"
```

**Second choice: the GitHub MCP**, if the session has one (tool names vary by client, e.g. `mcp__github__*`; load deferred tools before deciding there's none). Check for an open PR from `$BRANCH` with its list-pull-requests tool, then create the PR with its create-pull-request tool: owner `$OWNER`, repo `$REPO`, title `$TITLE`, head `$BRANCH`, base `$BASE`, body from `$TMP/pr-description.md`. Use the MCP only to open the PR — never to commit or push files: commits and pushes always go through local git.

### Bitbucket Cloud

**The Atlassian connection (MCP).**

How to find it:
- Look for **any** Atlassian MCP tool in this session, not for a tool named after a Bitbucket operation. Names vary by client (`mcp__atlassian__*`, `atlassian.*`, `atlassian_*`, …). If your client lists some tools as deferred or loads them on demand, load the Atlassian ones before deciding there's no connection.
- Call `getAccessibleAtlassianResources`. A `bitbucket` product with `read-write` access means you can use it; keep its `cloudId`.
- The Bitbucket operations below are usually **not** listed as tools. Find each one with `discover` (e.g. "list bitbucket repository pull requests", "create bitbucket pull request") and run it with the execute tool `discover` names (`executeRead` / `executeWrite`), passing `cloudId` at the top level, not inside `inputs`. Never guess an operation name. Only if the client lists them as tools directly, call them directly.

1. **Existing PR:** `listBitbucketRepoPullRequests` with `workspaceId: $OWNER`, `repoId: $REPO`, `state: OPEN`, `q: source.branch.name="$BRANCH"`. If one comes back, report its URL and stop.
2. **Create:** `createBitbucketRepoPullRequest` with `workspaceId: $OWNER`, `repoId: $REPO`, `title: $TITLE`, `sourceBranch: $BRANCH`, `targetBranch: $BASE` (always pass it — never rely on the repo's default), `description`: the contents of `$TMP/pr-description.md`, `closeSourceBranch: true`.

The connection also offers merge, decline and approve. This skill never uses them.

### No way to open it, or another host

When there's no tool that can open the PR — no Atlassian connection or no Bitbucket `read-write` access on it, no `gh` or GitHub MCP, a permission error, or a host other than GitHub/Bitbucket — don't fail. Say which case applied. The branch is pushed; give the user:
- the title, and the description (inline, ready to paste) plus its file path;
- the link to open the PR by hand:
  - GitHub: `https://github.com/$OWNER/$REPO/compare/$BASE...$BRANCH?expand=1`
  - Bitbucket: `https://bitbucket.org/$OWNER/$REPO/pull-requests/new?source=$BRANCH&dest=$BASE`
- one line on what to set up so next time it opens automatically (connect the Atlassian MCP with Bitbucket access, or `gh auth login`).

### Creation failed

Report the error body. **Don't retry blindly** — the first call may have created the PR, and a second creates a duplicate. Check for an existing PR (above) before trying again.

### Report

- The PR URL, title and base branch.
- Anything from the checks the reviewer should know.

## Limits

- **Never tick a box you didn't verify** (when the template has any).
- **No merge, no approval of the PR, no declining or closing it.**
- **No force-push**, no `--no-verify`, no rebase or history rewriting.
- **No committing** uncommitted work to get it into the PR.
- **No secrets** in the title or description.
- **No "Generated with Claude Code"** or any other attribution line in the title or description.

## Per-project file

Optional: `.agents/pr.md` at the repo root. Everything in it is optional; anything missing falls back to the repo's own template and the defaults above.

```markdown
# Pull request settings

base: development
title: Merge {branch} to {base}
language: Portuguese (pt-BR)
tracker: jira
ticket_url: https://example.atlassian.net/browse/{ticket}

## Checks
- A database schema change has its migration file in the branch.

## Template
(the full PR template, in markdown — replaces the default)
```
