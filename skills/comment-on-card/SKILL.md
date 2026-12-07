---
name: comment-on-card
description: 'Comment on the branch''s card (Jira, or a GitHub issue) with its pull request: "PR: <link>" followed by the PR''s description. Checks first that the branch has a PR, and stops if it doesn''t. Use when the user asks to "comment the PR on the card", "comenta o PR no card", "put the PR in the ticket", or after opening a PR. Once invoked it posts without asking for confirmation.'
---

# Comment on Card

Post one comment on the branch's card:

```
PR: <pr_link>

<the PR's description, exactly as it is>
```

Invoking this skill is the user's permission to post. Don't ask for confirmation; report what you posted afterwards.

## Step 1 — Branch and card

```bash
BRANCH=$(git branch --show-current)
CARD=$(echo "$BRANCH" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
REMOTE=$(git remote get-url origin)
echo "branch=$BRANCH card=$CARD remote=$REMOTE"
```

- `BRANCH` empty (detached HEAD): **stop** and tell the user — there's no branch to look up a PR for.
- Ignore look-alikes that aren't cards (`UTF-8`, `SHA-256`).
- **No card in the branch name**: ask the user for the card key. Never guess one.
- For GitHub-issue projects, a leading number in the branch name (`123-fix-login`) is issue `#123` — confirm it with the user before commenting.

From `REMOTE`, work out the host (GitHub or Bitbucket), `OWNER` (owner or workspace) and `REPO` (without `.git`).

## Step 2 — Find the PR (before anything else)

Look for an **open** PR whose source branch is `BRANCH`. Only open PRs count: a comment means something is still pending, and a merged, declined or closed PR has nothing pending.

**Bitbucket** — through the Atlassian connection (MCP). Look for any Atlassian MCP tool (names vary by client: `mcp__atlassian__*`, `atlassian.*`, …; load deferred ones first). The Bitbucket operations are usually reached through `discover` and the execute tool it names (`executeRead`), with `cloudId` at the top level:
- `listBitbucketRepoPullRequests` — `workspaceId: $OWNER`, `repoId: $REPO`, `state: OPEN`, `q: source.branch.name="$BRANCH"`.
- `getBitbucketRepoPullRequest` for the PR found — its link and full `description`.

**GitHub** — with `gh` (or the GitHub MCP if there's no `gh`):

```bash
gh pr list --head "$BRANCH" --state open --json number,url,body --limit 5
```

**No open PR for the branch**: **stop and tell the user** — say whether the branch has no PR at all (suggest `create-pr`) or only a merged/closed one (nothing pending, so nothing to comment). Don't comment anything.

**No way to look it up** (no Atlassian connection with Bitbucket access, no `gh`): stop and say which one is missing. Don't ask the user for the link and carry on — the description has to come from the PR itself.

## Step 3 — Build the comment

1. Take the PR's link (the web URL people open, e.g. `https://bitbucket.org/<workspace>/<repo>/pull-requests/<id>`) and its description.
2. Copy the description **exactly** — no rewording, no translation, no trimming of sections.
3. The comment is:
   ```
   PR: <pr_link>

   <description>
   ```
   If the description is empty, the comment is just `PR: <pr_link>`.

## Step 4 — Post it

Always post a **new** comment, even if the card already has one for the same PR: a bug found later gets its fix in the same PR, and each round is its own comment. Never edit an earlier comment.

**Jira:** `addOrEditJiraIssueComment` with `issueIdOrKey: $CARD`, `commentBody`: the comment, in markdown (the default). Get the `cloudId` from `getAccessibleAtlassianResources` if you don't have it.

**GitHub issue:** `gh issue comment <n> --body-file <file with the comment>`.

## Report

- The card, the PR it came from (link), and the comment id.
- Whether the comment is **public**: on a card linked to a customer portal (Jira Service Management), a public comment can reach the client. The PR description is written for developers — if the card is customer-facing, say so and offer to turn it into an internal note.

## Limits

- **No open PR, no comment.** Never post without an open PR found in Step 2.
- **No changes to the description.**
- **Never move, edit or close the card** — only comment.
