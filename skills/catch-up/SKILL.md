---
name: catch-up
description: >-
  Get back into an old thread, branch, or PR. Use for "catch up", "catch me
  up", "do we still need this?", or requests to modernize or rebase an old PR
  or branch.
---

# Catch up

Find the next useful move. A catch-up alone is a briefing. Investigate as far
as you can without changing the work or posting anything. If the user also
asked you to act, carry that through within the scope they gave you.

## What still needs doing?

Recover the goal from the thread, PR description or linked issue, including
later corrections. Check it against the actual work, including uncommitted
edits. For a PR, read the live status, reviews, checks and full diff against
its real base.

Fetch the latest base and see what changed since the work diverged. Look for
other open or merged PRs tackling the same problem. Follow the evidence that
could change the decision. For example, try the original failing case on the
base, or trace whether anything still calls the code this branch fixes.

- If the need is gone, skip the rebase and show why it's safe to move on.
  A closed PR or a competing patch alone doesn't prove the problem is solved.
  When in doubt, keep the work and say what would settle it.
- If the goal still matters but the design no longer fits, propose the
  smallest rewrite. Stop before rebasing unless asked to do the rework.
- Otherwise, focus on the part still missing. Leave out anything the base
  already covers.

## When asked to modernize or rebase

Modernizing a PR includes updating its branch. Get explicit permission to
close, merge, retarget or comment.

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
