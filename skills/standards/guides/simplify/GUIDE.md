# Simplify

Make a working change as small and simple as it can be while it still fixes
something a user would notice. Use it on your own diff, on someone else's PR,
or as the brief for a subagent.

Behavior a user would notice must not regress. Code that only handles what
can't happen goes.

## 1. Name the impact

Before touching code, write the sentence from `standards` section 0 for each
problem the change fixes.

Keep every real case in scope, including those found during review. Drop
hypothetical cases and code that only serves them.

## 2. Prove each case

Show each problem with a failing test or a precise trace on the base branch.
For a regression introduced by the change, show what worked on the base
and where the new code breaks it. Drop cases you can't demonstrate.

## 3. Reconsider the design before cutting lines

Start from the base. Knowing all the cases now, what would you write from
scratch? Sketch the smallest change that reuses existing behavior. Name the
helpers, state or separate code paths that would disappear. Can one change
there replace several review fixes?

Compare both designs against the same cases. Take the simpler one or name
the concrete requirement it misses. A smaller line count alone proves little.

## 4. Cut what the design no longer needs

List every function the change adds, with its length and number of callers.
Inline each one-liner, or say in the report why it stays.

Delete anything the named cases no longer need. Repeat until a pass removes
nothing. Keep focused regression tests for distinct failures. Before removing
or combining tests, point to the surviving assertion for each failure on the
same path. A manual check cannot replace it.

Run the checks and repeat the step 2 proof for anything you changed.

## 5. Decide whether it should exist

Simplifying cuts code, not features. A small feature that works and stands on
its own can stay, whatever its line count. Recommend dropping a feature or
closing the PR only when what's left doesn't work properly, or costs more to
keep than the benefit is worth. Name that cost.

## 6. Report

At each measurement, count only files in scope. Start with
`git diff --numstat <base>`. For each untracked file, include the counts from
`git diff --no-index --numstat -- /dev/null <file>` (exit 1 means it differs).

- What a user saw before and sees now, in 3-6 plain bullets.
- What you reused and removed, or why the simpler design fell short.
- Before and after, give `+added/-removed` separately for production code
  and tests, plus total lines touched (additions + deletions) across all files.
- Flag any lost regression coverage and why.
- The proof from step 2 and the checks you ran.
- Or the recommendation to close, with the evidence.

## As a subagent brief

Point the subagent at this guide and the `standards` skill. Then add what it
can't know:

- the change, its branch, and its base;
- who uses the code, and what ships together;
- the pieces you already suspect, as pointed questions: "Is the new table
  needed, or can this be dropped?"
