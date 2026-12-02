---
name: review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements. Runs two independent reviewers (spec & behaviour, standards); "review spec" or "review standards" runs only one of them.
---

# Requesting Code Review

Dispatch two reviewer subagents in parallel to catch issues before they cascade:

- **Spec & Behaviour**: does the change do what the ticket asked, and does it actually work?
- **Standards**: is it written the way this codebase should be written?

Each reviewer gets precisely crafted context — never your session's history — and only its own axis. The Standards reviewer never sees the ticket, so "but it works" can't soften its review; the Spec reviewer isn't asked about style, so style notes can't bury a missing requirement.

**Core principle:** Review early, review often.

## Scope

By default both reviewers run (**full**). The user can narrow it:

| Scope | Asked as | Runs |
|---|---|---|
| `full` | "review", "review my branch" | both reviewers |
| `spec` | "review spec", "check it against the ticket", or the `spec-review` skill | Spec & Behaviour only |
| `standards` | "review standards", "check the code style/conventions" | Standards only |

Only the user narrows the scope — never narrow it yourself to save time or because the change looks small. Record the scope: it goes in the report header and the round file. Everything below applies to every scope, skipping what belongs to a reviewer that isn't running:
- `standards` skips step 2 (no ticket is needed).
- `spec` skips collecting the standards sources in step 3.

## When to Request Review

**Mandatory:**
- After completing major feature
- Before merging into the base branch

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing complex bug

## How to Request

**0. Base branch, and full review or re-review?**

Take the base branch from the repo's remote, not a hardcoded `main` — it varies between projects:
```bash
BASE_BRANCH=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
# origin/HEAD missing locally? `git remote set-head origin --auto` sets it, then re-run the line above
git fetch origin "$BASE_BRANCH" -q
CUR=$(git branch --show-current)
```
If the user says the change targets a different branch than the default (e.g. a PR into `development`), use that branch instead.

Each round's verified findings are saved per **review unit** (step 7), inside `.git/` so they're never committed. On a feature branch, the unit is the branch. On the base branch itself, it's the unpushed work since the last push — so pushing ends the unit, and the next change starts fresh instead of being treated as a fix for old findings:
```bash
KEY=$(echo "${CUR:-detached}" | tr '/' '_')
[ "$CUR" = "$BASE_BRANCH" ] && KEY="${KEY}@$(git rev-parse --short "$(git merge-base "origin/$BASE_BRANCH" HEAD)")"
STATE_DIR="$(git rev-parse --git-dir)/claude-review/$KEY"
ls "$STATE_DIR"/round-*.md 2>/dev/null | sort -V | tail -1   # latest round, if any
```

- **No saved round** → round 1: a **full review** (steps 1–7 as written).
- **A saved round exists** → a **re-review**: only the fixes since that round, judged against the findings that were still open. See [Re-review rounds](#re-review-rounds). Tell the user which round this is.
- **The user asks for a full review** ("review everything again", the ticket changed, a big rework) → ignore the saved rounds, delete `$STATE_DIR`, and start at round 1.

**1. Decide what to review, and write the diff to a file:**

The review compares `BASE_SHA` to `HEAD_SHA`. `HEAD_SHA` is a commit, or — when uncommitted changes are included — a **snapshot** of the working tree: a git tree object built in a throwaway index, so the user's real index and files are never touched. It includes staged, unstaged and new untracked files, and leaves out anything `.gitignore` excludes:
```bash
snapshot_tree() {
  local idx; idx=$(mktemp); cp "$(git rev-parse --git-dir)/index" "$idx"
  (cd "$(git rev-parse --show-toplevel)" && GIT_INDEX_FILE="$idx" git add -A && GIT_INDEX_FILE="$idx" git write-tree)
  rm -f "$idx"
}
DIRTY=$(git status --porcelain | head -1)                          # uncommitted changes?
UNPUSHED=$(git rev-list --count "origin/$BASE_BRANCH..HEAD")       # commits not on the remote base
```

Pick the mode:

- **On a feature branch** (`CUR` ≠ `BASE_BRANCH`) → review the whole branch against the remote base (the local base branch is often stale; the merge-base also excludes anything merged in from it):
  ```bash
  BASE_SHA=$(git merge-base "origin/$BASE_BRANCH" HEAD); HEAD_SHA=$(git rev-parse HEAD)
  ```
  If `DIRTY` is set, tell the user the uncommitted changes aren't included and offer to include them (`HEAD_SHA=$(snapshot_tree)`).

- **On the base branch itself, or detached** → there's no branch to compare, so review the work that isn't on the remote yet. Offer only the options that have something in them; if only one does, use it and say so:

  | Option | When offered | Range |
  |---|---|---|
  | Unpushed commits | `UNPUSHED` > 0 | `BASE_SHA=$(git merge-base "origin/$BASE_BRANCH" HEAD)`, `HEAD_SHA=$(git rev-parse HEAD)` |
  | Uncommitted changes | `DIRTY` set | `BASE_SHA=$(git rev-parse HEAD)`, `HEAD_SHA=$(snapshot_tree)` |
  | Both | both | `BASE_SHA=$(git merge-base "origin/$BASE_BRANCH" HEAD)`, `HEAD_SHA=$(snapshot_tree)` |

  If neither has anything, there's nothing unreviewed: say so, and offer to review a range the user names instead (e.g. "the last 3 commits" → `BASE_SHA=$(git rev-parse HEAD~3)`, `HEAD_SHA=$(git rev-parse HEAD)`).

- **The user names a range** ("review the last 3 commits", "since abc123") → use it as given, in any situation.

Record the mode (`branch`, `unpushed`, `uncommitted`, `unpushed+uncommitted`, or `range`) — it goes in the report header and the round file.

Before dispatching, confirm the range is valid and non-empty — a bad ref or empty diff should fail here, not inside the reviewers (an empty diff tends to come back as a false "looks clean"):
```bash
[ -n "$BASE_SHA" ] && [ -n "$(git diff --stat "$BASE_SHA" "$HEAD_SHA")" ] || echo "STOP: bad base or empty diff"
```
If it prints STOP, fix the base before going further.

Write the diff to a temp file. Never paste it into the conversation — the coordinator only needs the stat; the reviewers read the file:
```bash
TMP=$(mktemp -d)
git diff "$BASE_SHA" "$HEAD_SHA" > "$TMP/review.diff"
git diff --stat "$BASE_SHA" "$HEAD_SHA"
```
Both reviewers read the same file, so they review the same snapshot even if the branch or the files change while they work.

**2. Get the spec (the ticket):** (skip when the scope is `standards`)

Fetch it in this session, not inside the reviewer. On a re-review, reuse the ticket key from the latest round file and skip the search.

**a. Which tracker.** If the repo has a `.agents/review.md` with a `tracker:` line (`jira`, `github`, or `none`), use it and skip the guessing below. Otherwise infer it from the reference you find in (b).

**b. Find the reference**, stopping at the first place that has one:

1. **Branch name**
   ```bash
   git branch --show-current
   ```
2. **Commit messages on the branch**
   ```bash
   git log --format='%s%n%b' "$BASE_SHA..HEAD"    # commits only; a working-tree snapshot has no message
   ```
3. **The branch's open PR**, on GitHub only (`gh` installed and `origin` points to github.com):
   ```bash
   gh pr view --json number,title,body,closingIssuesReferences 2>/dev/null
   ```

What counts as a reference:
- **Jira-style key** — `[A-Z][A-Z0-9]+-[0-9]+`, e.g. `DEV-17004`, `BOMI-12`. Ignore look-alikes that aren't tickets (`UTF-8`, `SHA-256`, `ISO-8859`); a key that fails to fetch is discarded, not reported.
- **GitHub issue** (only when `origin` is on github.com) — `#123` or `Closes #123` in commits/PR, an issue in the PR's `closingIssuesReferences`, or a leading number in the branch name (`123-fix-login`, `issue-123`, `feature/123-…`).

If one place has several different references, list them and ask the user which one the change is for.

**c. Fetch it:**

| Reference | Fetch with |
|---|---|
| Jira key | Atlassian `getJiraIssue` |
| GitHub issue | `gh issue view <n> --json title,body,comments` |

Keep the title, description, acceptance criteria, any comments that change the scope, and the subtasks and linked tickets (titles only) if the tracker returns them.

From what you read, write two lists to go with the ticket text:

```
In scope:
1. <each thing the ticket asks for, one per line — acceptance criteria if it has them, otherwise drawn from the description and scope-changing comments>

Out of scope:
- <each thing the ticket excludes, with where that came from>
```

- **In scope** is what the Spec reviewer checks requirement by requirement. Keep the ticket's wording; don't add requirements the ticket doesn't state.
- **Out of scope** comes only from the ticket: an explicit "out of scope" / "não inclui" section, comments moving part of the work elsewhere ("fica para outro card"), and subtasks or linked tickets that cover a part of it. Note the source for each, e.g. `screen B — moved to DEV-123 (comment, 12/03)`.
- If the ticket excludes nothing, write `Out of scope: not stated`. Don't infer exclusions yourself.
- Report what the ticket says, not your opinion of the change — this is input for the reviewer, not a judgement.

**d. Show what you found before dispatching:** one line, e.g. `Spec: DEV-17004 — <title> (from branch name)`. A GitHub number guessed from the branch name is the one ambiguous case: confirm it with the user before reviewing, since `123` in a branch name may not be an issue at all.

**e. Fallbacks:**
- No reference anywhere → ask the user for the ticket key or link.
- Reference found but the tracker's tool isn't available here (no Atlassian connection, no `gh`), the fetch fails, or the tracker is something else (Linear, GitLab, Trello…) → ask the user to paste the ticket text.
- No ticket exists (or `tracker: none`) → ask for a one-paragraph description of what the change should do, and use that as the spec.

Record the reference and where it came from; it goes in the report header and the round file.

**3. Dispatch the reviewers in the scope (both in parallel for `full`):**

First, if the Standards reviewer runs, collect its sources. Three layers, highest priority first — a higher layer overrides a lower one where they conflict:

| Layer | Source | Used |
|---|---|---|
| 1. Project notes | the `## Standards` section of `.agents/review.md` in the repo (same optional file as `tracker:`) | when present |
| 2. Repo docs | `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `STYLEGUIDE.md`, `CLAUDE.md`, `AGENTS.md` — at the root, in `.github/` or `docs/`, plus any `CLAUDE.md`/`AGENTS.md` in a folder containing a changed file | when found |
| 3. Baseline | this skill's [standards.md](standards.md) | **always** |

```bash
# repo docs: root, .github/, docs/
git ls-files | grep -iE '^(\.github/|docs/)?(CODING_STANDARDS|CONTRIBUTING|STYLEGUIDE|STYLE_GUIDE|CLAUDE|AGENTS)\.md$'
# nested CLAUDE.md / AGENTS.md in folders on the path to a changed file
git diff --name-only "$BASE_SHA" "$HEAD_SHA" | while read -r f; do
  d=$(dirname "$f"); while [ "$d" != "." ]; do
    for n in CLAUDE.md AGENTS.md; do [ -f "$d/$n" ] && echo "$d/$n"; done; d=$(dirname "$d")
  done
done | sort -u
```

Don't read these files yourself — pass their paths and let the reviewer read them. Use absolute paths, and the baseline's absolute path from this skill's base directory. Tell the user which sources were found, in one line (e.g. `Standards: CONTRIBUTING.md, baseline`). Finding no repo docs is normal: the baseline still applies.

Then issue one `general-purpose` subagent call per reviewer in the scope — for `full`, both in the same message — in the foreground. Even a single reviewer runs as a subagent: its value is judging the change without this session's history.

| Reviewer | Template | Gets |
|---|---|---|
| Spec & Behaviour | [spec-reviewer.md](spec-reviewer.md) | diff file, SHAs, ticket text, context (if any) |
| Standards | [standards-reviewer.md](standards-reviewer.md) | diff file, SHAs, the standards sources by layer |

**Placeholders:**
- `[DIFF_FILE]` - Path to `$TMP/review.diff` from step 1 (both)
- `[BASE_SHA]` / `[HEAD_SHA]` - From step 1 (both). When `HEAD_SHA` is a snapshot, fill it as `<tree id> (snapshot of the working tree — uncommitted changes included)` so the reviewer knows it isn't a commit.
- `[TICKET]` - The ticket key, its text, and the In scope / Out of scope lists from step 2 (Spec reviewer only)
- `[CONTEXT]` - Spec reviewer only. Facts the reviewer can't see in the ticket or the diff and would otherwise report wrongly — e.g. "part 1 of 2; the screen changes come in another PR", "the column was created manually; the migration is in a separate task", "depends on PR #123". **Never** a summary of what the code does, how it was done, or a claim that it works: that's the author's view of the change, and judging the change without it is the point of an isolated reviewer. Usually "None".
- `[STANDARDS_SOURCES]` - The source paths grouped by layer (Standards reviewer only), e.g.
  ```
  1. Project notes: /repo/.agents/review.md (## Standards section only)
  2. Repo docs: /repo/CONTRIBUTING.md, /repo/api/CLAUDE.md
  3. Baseline: <absolute path of this skill's directory>/standards.md
  ```
  Omit an empty layer; the baseline is always there.
- `[PREVIOUS_FINDINGS]` - Re-review only: that reviewer's open/escalated findings from the latest round file. Round 1: "None — this is a full review."

Never give the Standards reviewer the ticket, the context, or the Spec reviewer's output. Never give either reviewer your own summary or opinion of the change.

**4. Verify the findings before showing them:**

Reviewers can be confidently wrong: a wrong line, a line outside the change, code that isn't there. Treat each report as unconfirmed until checked. This is not a re-review — open only the lines the reviewers point at.

Check a finding when any of these is true:
- It has no `file:line` → search the code for what it describes.
- Its line is outside the diff (`git diff -U0 "$BASE_SHA" "$HEAD_SHA" -- <file>` shows the changed ranges) → confirm it's really caused by the change, not old code.
- It's Critical or Important → always open the cited line.

For each checked finding:
- **Holds up** → keep it, correcting the location if the reviewer had it wrong.
- **Doesn't hold up** (the code isn't there, or isn't what the reviewer described) → remove it.
- **Can't tell from the code alone** → keep it, marked "unverified".

Findings the reviewers themselves marked as suspicions stay suspicions: never present one as a confirmed issue, and don't let a suspicion alone set a FAIL verdict unless you confirmed it here.

If removals leave a report with no Critical or Important issues, update its verdict line (FAIL → PASS, ISSUES → PASS). Below the reports, list what you removed, one line each with the reason, so nothing disappears silently.

**5. Aggregate:**

Present the verified reports under their own headings. Apart from step 4's removals and corrections, keep them as the reviewers wrote them. Do **not** merge, dedupe or re-rank findings across them.

Each report may include a **Tech Debt Noticed** section: legacy problems the change didn't cause. Show it as is — it needs no verification, never counts toward a verdict, and is there so the user can open a follow-up ticket if they want. If a reviewer filed a problem in the new code as tech debt, or a legacy problem as a finding, move it to the right place.

```
Reviewed: <mode> — <BASE_SHA> → <HEAD_SHA, or "working tree"> (base branch: origin/<BASE_BRANCH>)
Scope: <full | spec | standards>
Spec: <reference> — <title> (from <branch name | commits | PR | user>)    # omit for scope standards

## Spec & Behaviour — SPEC VERDICT: PASS | FAIL
[report]

## Standards — STANDARDS VERDICT: PASS | ISSUES
[report]

## Removed in verification
[One line each: the finding and why it didn't hold up, or "None"]

## Ready to merge? Yes | With fixes | No
```

For a narrowed scope, replace the skipped reviewer's section with one line — `## Standards — not run (scope: spec)` — and qualify the merge verdict: `Ready to merge? Yes (spec only — standards not reviewed)`.

The merge verdict is a fixed rule, not a judgement across the reports:
- **No** — any Critical issue in either report
- **With fixes** — no Critical, but any Important issue in either report
- **Yes** — only Minor issues, or none

**6. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if a reviewer is wrong (with reasoning) — the reason is saved with the finding and the reviewer sees it next round
- If the Standards reviewer lists Missing Standards, offer to add the rule where it belongs: the repo's docs or `.agents/review.md` if it's specific to this project, the baseline only if it holds in any codebase

**7. Save the round:**

Write `$STATE_DIR/round-<N>.md` (create the directory if needed), so the next run can re-review instead of starting over:

```
Round: <N>
Scope: <full | spec | standards>
Mode: <branch | unpushed | uncommitted | unpushed+uncommitted | range>
Reviewed: <BASE_SHA>..<HEAD_SHA>    # HEAD_SHA may be a snapshot tree id
Ticket: <reference> (<tracker>)

## Spec findings
- S1 [Critical] file:line — <finding> | status: open | disputed: 0 | user: <pushback reason, or empty>
- S2 ...

## Standards findings
- T1 [Important] file:line — <finding> | status: open | disputed: 0 | user: ...
```

- Copy the other reviewer's findings from the previous round unchanged when it didn't run this time, so nothing is lost between scopes.
- Save only verified findings (after step 4), not removed ones, suspicions-turned-false, or Tech Debt Noticed.
- Give every finding a stable id: `S<n>` for Spec, `T<n>` for Standards. Ids carry over between rounds; new findings get the next free number.
- Status is one of `open`, `resolved`, `escalated`, `accepted` (the user decided to keep the code as is after an escalation).
- If the user pushes back on a finding during this session, record their reason in `user:` before saving.
- `disputed` counts the re-review rounds in which the reviewer kept a finding open despite a `user:` reason. When a reviewer returns STILL OPEN for a finding that already had a `user:` reason, add 1. At 2, the finding becomes ESCALATE.

## Re-review rounds

From round 2 on, the reviewers don't review the whole branch again. Each gets **only the fixes since the last round** and **only its own findings that were still open**. This keeps re-reviews cheap and stops the loop where every round finds something new.

**Range:** from what the last round reviewed to now.
```bash
PREV_HEAD=<HEAD_SHA from the "Reviewed:" line of the latest round file>
git cat-file -e "$PREV_HEAD" 2>/dev/null || echo "STOP: last round's snapshot no longer exists"
# only when PREV_HEAD is a commit (a snapshot tree has no history to check):
[ "$(git cat-file -t "$PREV_HEAD" 2>/dev/null)" = commit ] && { git merge-base --is-ancestor "$PREV_HEAD" HEAD || echo "STOP: history rewritten since last round"; }
```
If it prints STOP, the fixes can't be isolated: tell the user and do a full review instead. Causes: a rebase, amend or force-push since the last round, or — for a snapshot — git's cleanup having deleted it (snapshots aren't on any branch, so `git gc` can remove them after about two weeks).

Otherwise set `BASE_SHA=$PREV_HEAD`, and set `HEAD_SHA` the same way as step 1 would for the current state: a snapshot if there are uncommitted changes to include (always, if the last round included them — the fixes may still be uncommitted), the current commit if not. Then run step 1's range check and diff file with these. Comparing two snapshots, or a snapshot and a commit, works the same way: the diff is exactly what changed since the last round. An empty fix diff means nothing changed: say so and stop.

**Scope across rounds:** a re-review runs only the reviewers in this run's scope. If a reviewer in scope has **never run** for this unit (no earlier round had it in its scope), it gets a full review — step 1's original range and diff, `[PREVIOUS_FINDINGS]` "None — this is a full review." — while the other gets the re-review below.

**Dispatch:** as in step 3, plus `[PREVIOUS_FINDINGS]` — the open and escalated findings from the latest round file, with their ids, statuses and `user:` reasons. Each reviewer gets **only its own** findings (S-ids to Spec, T-ids to Standards). The Spec reviewer still gets the ticket; the Standards reviewer still doesn't. Each template's **Re-review** section tells the reviewer what to do with them.

**Verdict per earlier finding** (the reviewer returns one per id):
- **RESOLVED** — the fix addresses it.
- **STILL OPEN** — not addressed, or only partly. The reviewer says what's still missing, without repeating its earlier wording.
- **ESCALATE** — the reviewer still holds its position, the user disagrees (`user:` reason given), and this is the second round of that disagreement (`disputed` reaches 2 — the coordinator counts this, not the reviewer). It's a decision for the user, not another round.

**New findings** are allowed only in lines the fix diff changed — a regression the fix introduced. Problems elsewhere in the branch that the first round didn't raise are out of scope for a re-review; if one is serious, the reviewer lists it under Not Verified as "outside this round's scope" so the user can ask for a full review.

**Verification and report:** step 4 applies to new findings and to every STILL OPEN Critical or Important finding. In the report, show each earlier finding with its id and verdict, then any new findings. For each ESCALATE, show the reviewer's position and the user's reason side by side and ask the user to decide: fix it (status stays `open`) or keep the code (status becomes `accepted`, and it stops coming back).

**Merge verdict:** same rule as step 5, counting STILL OPEN and new findings. `accepted` and RESOLVED don't count. An unresolved ESCALATE counts as its original severity until the user decides.

## The per-project file (optional)

A repo can hold a `.agents/review.md` to tune the review for that project. Both parts are optional; without the file, the skill guesses the tracker and uses the repo docs plus the baseline.

```markdown
tracker: jira        # jira | github | none — skips the tracker guessing in step 2

## Standards
- Rules for this project that its docs don't state, one per line.
  They override the repo docs and the baseline where they conflict.
```

If it shouldn't be committed to the project, keep it out of git locally by adding `.agents/review.md` to `.git/info/exclude`.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I'll just review the diff myself instead of dispatching reviewers" | You're the coordinator — reviewing the diff inline burns the context window you need to keep driving the work. Dispatch the reviewers: the diff and the evaluation live in their context, and only the findings come back to you. |
| "The reviewer needs my whole session history to understand the change" | Hand it precisely crafted context, never your session's history. That keeps the reviewer on the work product, not your thought process. |
| "One reviewer covering both is enough for a small change" | The split is what stops clean code from hiding a wrong implementation. Small diffs make both reviews cheap; keep both. Running a single reviewer is the user's call (scope), never yours. |
| "The Standards reviewer would do better with the ticket" | It would grade on intent instead of the code. Keep it blind to the spec. |
| "A quick summary of what I built will help the reviewer" | It tells the reviewer where to look and what to accept. The ticket says what should be done, the diff shows what was done — the summary is your claim about the second, which is what the review is testing. |

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback
- Let one report's verdict override the other's
- Show a Critical or Important finding you haven't checked against the code
- Re-review the whole diff yourself during verification — check only what the reviewers cite
- Paste the diff into the conversation — it goes in the temp file
- Hardcode `main` as the base — read it from `origin/HEAD`
- Re-review the whole branch in round 2+ unless the user asked for a full review
- Send a finding into a third round of disagreement — escalate it to the user

**If a reviewer is wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification
