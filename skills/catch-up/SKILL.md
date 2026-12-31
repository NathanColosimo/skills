---
name: catch-up
description: >-
  Catch up on an old thread, branch, or PR. "Catch up" and "catch me up" can
  update our PR or close it if clearly superseded. Also use for "do we still
  need this?" and requests to modernize or rebase a PR or branch.
---

# Catch up

“Catch up”, “catch me up” and `$catch-up` authorize you to bring this task's
own open PR up to date, including a lease-protected force-push, or close it
when clearly superseded. Do that without asking. Never merge on a catch-up.

Respect narrower requests. A status-only request or “do we still need this?”
alone is read-only. “Modernize” or “rebase” alone only permits updating the
target. Leave other people's PRs alone.

## What still needs doing?

Recover the goal from the thread, PR description or linked issue, including
later corrections. Check it against the actual work, including uncommitted
edits. For a PR, read the live status, reviews, checks and full diff against
its real base.

Fetch the latest base and see what changed since the work diverged. Look for
other open or merged PRs tackling the same problem. Follow the evidence that
could change the decision. For example, try the original failing case on the
base, or trace whether anything still calls the code this branch fixes.

Act within the permissions above. Where an action falls outside the request,
give the recommendation instead.

- If a merged fix or a clear replacement covers the whole goal, close our
  PR. Verify the behavior or compare the actual changes, then recheck that
  our PR is still open and unchanged before closing. Link the replacement in
  your briefing. Partial or uncertain coverage means keep the PR open.
- If the need disappeared for another reason, such as a retired feature,
  skip the rebase and recommend closing.
- If the goal still matters but the design no longer fits, propose the
  smallest rewrite. Stop before rebasing unless asked to do the rework.
- Modernize a behind PR when the goal and approach still hold. Keep the
  part still missing and leave out anything the base already covers.

## Modernize

For a local rebase, start at the local tip, including unpushed commits. For
a PR update, fetch and record its remote head and start there. Use a separate
worktree if the checkout is dirty or in use.

For a stack update, follow [stacked-prs](../stacked-prs/SKILL.md).
Otherwise rebase onto the latest base. Resolve conflicts by intent and
reconsider the approach if the base changed the rules.

Compare the old and new commit ranges with `git range-diff`, read the final
diff for lost or duplicated behavior, and run focused checks. Keep local
branches local. For a PR update, push only to its head branch with
`--force-with-lease` pinned to the recorded SHA. If it moved, fetch and
reassess.

## Brief the user

Lead with what the work was for and whether it's still worth doing. Link the
PR or issue if there is one. Give the current state, what you changed or
verified, any real blocker, and one recommended next move. Skip the history.
