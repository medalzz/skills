---
name: commit
description: 'Make atomic commits that follow the project''s message pattern — one commit per logical unit, with pre-commit checks (debug leftovers, secrets, files that shouldn''t be committed). The pattern comes from the project''s `.agents/commit.md`, else from its recent history, else Conventional Commits. Use when the user asks to commit ("commit this", "make the commits", "commit what I did") or finishes a change and wants it recorded. Once invoked it commits without asking for confirmation. Never uses `git add .`.'
---

# Atomic Commits

One commit per logical unit of work. Never one commit with everything that happens to be dirty in the tree.

Invoking this skill is the user's permission to commit. Don't ask for confirmation before each commit; explain how you split the work afterwards.

## Step 1 — Find the project's pattern

Use the first source that exists. Say which one you used in the final report.

**a. Project file: `.agents/commit.md`** at the repo root. It wins over everything below. See "Per-project file" at the end for its format.

**b. Recent history.** If there's no project file, infer the pattern from what the team already does:

```bash
git log -n 30 --no-merges --format='%s'
```

Follow the **majority** pattern. Ignore the odd commit that doesn't follow it. Work out:
- **Prefix segments** before the type, e.g. `[user][TICKET]` — and where each value comes from (the author's email name, the ticket key from the branch).
- **Types** in use (`fix`, `feat`, …) and whether there's a `(scope)`.
- **What a scope is**: top-level folder, module, package, app name. Check a few commits with `git show --stat --format='%s' <sha>` to see how the scope relates to the files changed.
- **Language** of the description (English, Portuguese, Spanish, …) and its style (imperative, lowercase, no final period).
- **Footer**, if the team uses one (`Refs DEV-123`, `Closes #45`).

If history has no clear majority (a new repo, or everyone does their own thing), fall through to the default.

**c. Default: Conventional Commits.** `type(scope): description`, in English, imperative, lowercase, no final period. Scope is the top-level folder or module the change lives in; omit it if the change spans the whole repo.

## Step 2 — Inspect before touching anything

```bash
git status
git diff
git diff --staged
```

Include untracked files in the analysis: they're part of the work unless they're scratch files.

- **Something already staged?** The user chose it. Commit exactly that as its own unit first (after the checks in Step 3), unless it clearly mixes unrelated work — then say so and stop.
- **Group the rest into logical units**: changes that only make sense together. A screen and the endpoint it posts to; a model and the query that feeds it; a function and the call sites updated for its new signature.
- **Order by dependency**: what one unit uses goes in first, so every commit leaves the code in a working state.
- **A file mixing two units**: commit it with the unit most of it belongs to and mention it in the report. Split hunks only if the user asks (build the partial patch and stage it with `git apply --cached`; `git add -p` is interactive and not available).
- **Leave out** files that aren't part of the work (scratch notes, local experiments) and list them in the report as left on purpose.
- **Never `git add .` or `git add -A`.** Always name the files.

## Step 3 — Pre-commit checks

Run these on the files of each unit before staging. If anything fails, **tell the user and stop**. Don't commit over it, and don't fix or remove it yourself without saying so.

- [ ] **Debug leftovers.** Temporary output (`console.log`, `print`, `var_dump`, `print_r`, `dd()`, `debugger`, `die`/`exit` added for testing), logging added only to trace a problem, and blocks of commented-out code. Permanent logging is fine: errors logged in a `catch`, audit trails, job/cron logs, logs behind a debug flag. Judge by intent and permanence, not by the function name.
- [ ] **Secrets.** No passwords, API keys, tokens, private keys or connection strings with credentials in the diff. Once pushed, a secret stays exposed even if removed later.
- [ ] **Files that shouldn't be committed.** `.env` and other local environment files; credential files; build output, minified bundles, dependency folders (`vendor/`, `node_modules/`) unless the repo clearly commits them on purpose (check whether earlier commits touch them); editor/IDE settings and OS files (`.DS_Store`); local logs.
- [ ] **Merge conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`) left in a file.
- [ ] **Syntax** of each touched file, with the language's own checker where it's installed (`php -l`, `node --check`, `python -m py_compile`, …). Skip languages with no quick checker.
- [ ] **Project checks**: anything listed under `## Checks` in `.agents/commit.md`.

Quick search over what will be committed:

```bash
git diff -- <files> | grep -nE '^\+.*(console\.log|var_dump|print_r|dd\(|debugger|<<<<<<<|>>>>>>>)'
```

A hit is a lead, not a verdict — read the line and judge it.

## Step 4 — Write the message

### Values

```bash
user=$(git config user.email | cut -d@ -f1)
ticket=$(git branch --show-current | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
echo "user=$user ticket=$ticket"
```

- **User** (only if the pattern has a user segment): empty means git has no `user.email` set. Stop and tell the user — the commit's authorship would be wrong too.
- **Ticket**: branches often have a prefix or suffix (`bugfix/DEV-14117`, `DEV-14309-v2`); only the key goes in the message. Ignore look-alikes that aren't tickets (`UTF-8`, `SHA-256`, `ISO-8601`). For GitHub-issue projects (the project file says `tracker: github`), a leading number in the branch name (`123-fix-login`) is the issue: `#123`.
- **No ticket is normal.** Small fixes found in passing, tech debt, docs, and internal tools often have none. Drop the ticket segment and carry on: `[user] type(scope): description`. Never invent a key, and never block a commit for lack of one.

### Subject line

- Follow the pattern from Step 1 exactly: segments, type, scope, language, case.
- **The whole line is at most 72 characters, prefixes included.** If it doesn't fit, shorten the description; the rest goes in the body.
- Say **what** changed, not how. Never "adjustments", "fixes", "changes", "updates", "wip".

### Types (unless the project defines its own)

| Type | Use |
| --- | --- |
| `feat` | New feature or screen |
| `fix` | Bug fix |
| `refactor` | Restructure with no change in behaviour |
| `perf` | Performance improvement |
| `style` | Formatting, lint, CSS only |
| `docs` | Documentation |
| `test` | Tests |
| `build` | Build system or dependencies |
| `ci` | CI configuration |
| `chore` | Maintenance and config that fits nothing above |

If the history uses a type that's not on this list (e.g. `sql`), the project's types win.

### Body and footer (optional)

- Add a body when the **why** isn't obvious from the subject: the cause of a bug, a trade-off, a decision. Wrap at 72 characters. Don't list the files — the diff shows them.
- Footer only if the project uses one. A plain reference (`Refs DEV-123`, `Refs #45`) is the safe default. `Closes`/`Fixes` can move a Jira card or close a GitHub issue automatically on merge — use them only when the project file or the user says so.

## Step 5 — Commit

For each unit, in order:

```bash
git add -- <specific files>
git diff --staged --stat      # confirm exactly what's going in
git commit -F - <<'EOF'
type(scope): description

Optional body.
EOF
```

- **A pre-commit hook fails**: the commit didn't happen. Report the hook's output and stop. Never `--no-verify`. If the hook only reformatted files (a formatter), re-stage those same files and commit once more.
- After each commit, report its short SHA and subject, then go straight to the next unit — don't ask.

When done, report:
1. Each commit: SHA, subject, and one line on why those files went together.
2. Which pattern source was used (project file, history, or default).
3. `git status` — and what was left uncommitted on purpose, and why.

## Limits

- **No push.** Committing and publishing are separate decisions.
- **No fixing code to make a commit pass.** Report and stop.
- **No `git add .` / `git add -A`**, ever.
- **No `--amend`, rebase, or other history rewriting** unless the user asks.
- **No `--no-verify`.**

## Per-project file

Optional: `.agents/commit.md` at the repo root. Everything in it is optional; anything missing falls back to history, then the default. To keep it out of the repo, add `.agents/commit.md` to `.git/info/exclude`.

```markdown
# Commit pattern

format: [{user}][{ticket}] {type}({scope}): {description}
format_no_ticket: [{user}] {type}({scope}): {description}
language: Portuguese (pt-BR)
tracker: jira          # jira | github | none
footer: Refs {ticket}  # or "none"

## Scopes
The top-level folder of the changed files: operacional, fiscal, comercial, api, ...

## Types
Standard list, plus `sql` for schema-only changes.

## Checks
- A database schema change includes the matching migration file in the same commit.
```
