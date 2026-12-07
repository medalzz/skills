# skills I often use

| Skill | What it does |
|---|---|
| `commit` | Atomic commits — one per logical unit — following the project's message pattern, with checks for debug leftovers, secrets and files that shouldn't be committed. |
| `create-pr` | Pushes the branch and opens a pull request on GitHub or Bitbucket, titled `Merge <branch> to <base>`, with a short Cause / Fix description. |
| `review` | Reviews the branch with two independent reviewers: one checks it against the ticket and for bugs, the other against the project's coding standards. |
| `spec-review` | Shortcut for `review` with only the ticket/bugs reviewer — cheaper, for checking a card is done. |
| `commit-push` | Shortcut for `commit` followed by a push of the branch (never force-pushes). |
| `commit-push-create-pr` | Shortcut for `commit-push` followed by `create-pr`: commit, push and open the PR in one go. |
| `explain-to-user` | Finds why the system shows a message or behaves a certain way (usually from a support ticket) and ends with a short, plain-language message for the user explaining the cause and what to do. |
| `comment-on-card` | Comments on the branch's card with `PR: <link>` plus the PR's description. Stops if the branch has no open PR. |

## Installation

### Claude

Run inside Claude:

```
/plugin marketplace add git@github.com:medalzz/skills.git
/plugin install skills@medalzz
```

To update later:

```
/plugin marketplace update medalzz
```

### Codex

Run in the terminal (not inside a Codex chat):

```bash
codex plugin marketplace add git@github.com:medalzz/skills.git
codex plugin add skills@medalzz
```

To update later:

```bash
codex plugin marketplace upgrade medalzz
```

> When publishing changes, bump `version` in both `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, so installs pick up the new version.

## Usage

Ask in plain words — "commit this", "open the PR", "review my branch" — and the agent picks the right skill. To call one explicitly:

| | Claude Code | Codex |
|---|---|---|
| Commit | `/skills:commit` | `$commit` |
| Pull request | `/skills:create-pr` | `$create-pr` |
| Code review | `/skills:review` | `$review` |
| Spec-only review | `/skills:spec-review` | `$spec-review` |
| Commit and push | `/skills:commit-push` | `$commit-push` |
| Commit, push and open the PR | `/skills:commit-push-create-pr` | `$commit-push-create-pr` |
| Explain a behaviour | `/skills:explain-to-user` | `$explain-to-user` |
| Comment the PR on the card | `/skills:comment-on-card` | `$comment-on-card` |

### `commit`

Run it with uncommitted changes in the working tree. It:

1. Finds the message pattern: the project's `.agents/commit.md`, else the pattern most recent commits follow, else Conventional Commits.
2. Groups the changes into logical units and orders them so each commit leaves the code working.
3. Checks each unit for debug leftovers, secrets, `.env`/build/IDE files, conflict markers and syntax errors — and stops if it finds any.
4. Commits each unit without asking, then reports the SHAs and what it left uncommitted on purpose.

It never uses `git add .`, never pushes, never amends and never skips hooks.

To commit and push in one go, use `commit-push`: it runs `commit`, then pushes the branch — only if the commit step went through, never with force, and asking first when the branch is the base branch itself.

To also open the PR, use `commit-push-create-pr`: it runs `commit-push`, then `create-pr` — only if the first finished cleanly. It refuses to start on the base branch itself, since a PR needs its own branch.

### `create-pr`

Run it on a branch with its commits are done. It:

1. Finds the base branch (`base:` in `.agents/pr.md`, else the remote's default branch) and the ticket key in the branch name.
2. Reads the branch's diff and runs the same checks as `commit`, plus conflicts with the base.
3. Pushes the branch (never force-pushes) and opens the PR, titled `Merge <branch> to <base>`, with a short description:
   - bug fix: **Cause** (what the error is) and **Fix** (what was changed);
   - anything else: **Context** and **Change**.

It doesn't open a second PR if the branch already has one, and never merges, approves or closes PRs.

How it opens the PR:
- **GitHub:** `gh` logged in (`gh auth login`), or a GitHub MCP connection.
- **Bitbucket:** the Atlassian MCP connection with Bitbucket access.

Without any of them it still pushes and writes the description, and gives you the link to open the PR by hand.

### `review`

Run it before merging. By default it reviews the whole branch against the base branch; on the base branch itself it offers to review unpushed commits and/or uncommitted changes.

1. Finds the ticket (Jira key or GitHub issue in the branch name, commits or PR) and reads it. If it can't, it asks you for the key, the text, or a short description.
2. Collects the coding standards: `.agents/review.md`, the repo's docs (`CONTRIBUTING.md`, `CLAUDE.md`, `AGENTS.md`, ...), and the skill's own baseline rules.
3. Runs both reviewers in parallel, double-checks their findings, and reports in the terminal: verdict per reviewer, issues by severity, and whether it's ready to merge.

After you fix the findings, run it again: it reviews only the fixes and says which findings are resolved.

To run only one reviewer, ask for it: "review spec" (or the `spec-review` skill) checks only against the ticket; "review standards" checks only the coding standards. The report says which reviewer was skipped, and the merge verdict covers only what was reviewed.

### `explain-to-user`

Give it a ticket or a question like "what causes this message?". It:

1. Reads the ticket and finds where the message or behaviour comes from in the code.
2. Traces every condition that triggers it (with `file:line`) and says which one fits this case — and whether it's intended behaviour or a bug.
3. Gives read-only SQL queries to confirm it, and what each result means.
4. Once you paste the result: **the message for the user** — in the ticket's language, using only what the user sees in the system (screens, settings, record numbers), never code or SQL — then, for you, side effects of each option and a possible code fix it offers to make.

It doesn't change code or data, and only comments on the ticket when you ask — saying whether the comment went out public or internal.

### `comment-on-card`

Run it on a branch that has a PR. It:

1. Finds the branch's open PR. **No open PR → it stops and tells you**, without commenting (a merged or closed PR means nothing is pending).
2. Comments on the card from the branch name: `PR: <link>`, then the PR's description exactly as written.
3. Always posts a new comment, even if the card already has one for that PR — a later bug fix in the same PR gets its own comment.

It only comments — never moves or edits the card — and tells you whether the comment is public.

## Per-project settings (optional)

Each skill reads an optional file in the project's `.agents/` folder. Without it, the skills work out the pattern from the repo itself.

| File | Used by | What goes in it |
|---|---|---|
| `.agents/commit.md` | `commit` | Message format, language, scopes, types, extra checks |
| `.agents/pr.md` | `create-pr` | Base branch, title, language, ticket link, description template, extra checks |
| `.agents/review.md` | `review` | Ticket tracker (`jira`, `github`, `none`) and project coding standards |

Example `.agents/commit.md`:

```markdown
format: [{user}][{ticket}] {type}({scope}): {description}
format_no_ticket: [{user}] {type}({scope}): {description}
language: Portuguese (pt-BR)
tracker: jira
footer: Refs {ticket}

## Checks
- A database schema change includes its migration in the same commit.
```

Each skill's `SKILL.md` (under `skills/`) describes its file's full format. To keep a file out of the project's repo, add it to `.git/info/exclude`.
