---
name: spec-review
description: Review the change only against its ticket — does it do what was asked, and does it work? Runs the review skill's Spec & Behaviour reviewer alone, skipping the standards review. Use when the user asks to check work against the ticket or card, "spec review", "does this do what the card asked", or before moving a card to testing.
---

# Spec Review

This is a shortcut. Run the `review` skill with scope **spec** and follow it exactly — base branch, ticket lookup, verification, report and re-review rounds all come from there.

How to load it:
- Invoke the `review` skill if your client can (in Claude Code, the plugin's `review` skill), telling it the scope is `spec`.
- Otherwise read `../review/SKILL.md` — the `review` folder next to this skill's folder — and follow it with scope `spec`.

Don't review the change yourself here, and don't widen the scope: if the user also wants the standards checked, that's the full `review`.
