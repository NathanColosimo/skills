---
name: find-the-hill
description: Turn a fuzzy task into a goal an agent can hill-climb on its own, with a score to push and a check it can't game, then write the prompt. Use when the user says "find the hill", "make this verifiable", or "how do I hill climb this".
---

# Find the hill

An agent can keep improving something on its own only if it can tell
whether its last change made it better. Find that signal for the task, then
write the prompt that climbs it.

## 1. Name the goal

Ask what the work is for, not which steps it takes. "Send the weekly
report" is a step. "Leadership knows which deals are at risk" is the goal.
Restate the goal in one sentence.

## 2. Find the score

Pick the strongest check you can reach:

| Check | Examples |
|---|---|
| Proved | Type check, property tests, a formal model with no counterexample |
| Matches a reference | Same input gives the same output as the original; screenshot diff is zero; replayed key taps give the same frames |
| Measured | p50 ms, model loss, failing tests, top-1 accuracy on labeled queries |
| Ranked by judges | Models compare our UI with two rival apps, side by side |
| Scored by a judge | One model rates it 1 to 10 |

Higher in the table is better. Counting beats rating: "12 failing cases"
climbs better than "7/10", and zero is a natural place to stop.

## 3. When there's no obvious score

- **Find a reference:** an old version, a competitor, the original. Then
  the goal is to match it or beat it.
- **Turn real examples into cases:** past bugs, real queries, user
  complaints. The score is how many pass.
- **Turn the worst cases into a benchmark:** a slow network, huge data, a
  weak device.
- **Split taste into parts you can check,** and let judges rank the rest.
- **Ask what, other than you or me, would show the result is right.** That
  thing is the check.

If nothing settles it, it's a preference. Say so and leave it to the user.

## 4. Keep it honest

- The agent never edits the check, the reference, or the tests to move the
  number.
- Pair the score with what it could trade away, like correctness or speed.
- Judges don't know which version is new.

## 5. Write the prompt

Your prompts should feel a little delusional. "Make this 100x faster" or
"delete half the codebase without breaking anything" pushes the agent
toward big changes that "make it 20% faster" never would. Ask it to prove
things empirically.

```
<Goal>. Measure it with <check>; <higher|lower> is better. It's <now> today.
Make one change at a time and measure it. Keep it if the score improves
and <what must not break> still holds; otherwise revert it. Don't edit
<the check>. Keep going until <target>. Prove it empirically: show the
before and after.
```

## Reply

The goal, the score and how it's checked, and the prompt.
