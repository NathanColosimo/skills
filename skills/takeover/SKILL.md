---
name: takeover
description: Take over existing work. Use when the user asks to take over a PR, branch, or agent thread, or requests a takeover.
---

# Takeover

Use [catch-up](../catch-up/SKILL.md) to find what remains of the original
goal before starting a continuation. If the goal still stands, finish it,
including any rework it needs.

For a replacement PR, bring the original commits onto a new branch and add
your fixes separately. Honor requests to continue in place or in a stack.
Apply catch-up's rebase guidance to the continuation. Leave the original PR
alone unless the user authorized changing it.

Preserve Git authorship and co-author trailers. Credit contributors in the PR
description and link the original PR. For a squash, carry human credit into
the merge commit using verified identities.

Simplify the inherited diff with `standards`. Reproduce the original problem,
try realistic workflows, and recheck the source for changes before finishing.
If asked for a PR, use `pr-writing` and stay with it using `babysit-pr`.

Report what you inherited, what you changed, how you kept credit, what you
verified, and what remains.
