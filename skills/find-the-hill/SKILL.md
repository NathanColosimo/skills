---
name: find-the-hill
description: Turn a fuzzy task into a goal an agent can hill-climb in a loop without a human. Finds a score, a frozen checker, guards, and a stop rule, then writes the loop prompt. Use when the user says "find the hill", "make this verifiable", "how do I hill climb this", "turn this into a loop", or wants a /loop or /goal prompt for open-ended work.
---

# Find the hill

An agent can work alone for hours only if it can tell, without asking you,
whether its last change made things better. Your job is to find that signal
for the task, make it hard to cheat, and write the prompt that climbs it.

Don't start the loop. The output is a climb card and a loop prompt the user
approves.

## 1. Find the goal, not the process

Ask what the work is for. "Send the weekly report" is a step. "Leadership
knows which deals are at risk" is the goal. Score the goal, or a step that
clearly drives it, never a step for its own sake.

Restate the goal in one sentence and get a yes before going on.

A loop only pays when each result changes the next attempt. If nothing the
agent learns from one round would change the next, it's a scheduled task,
not a climb.

## 2. Pick the strongest checker you can reach

Climb the highest rung that works. A lower rung is fine, but say which one
you're on, because the risk of cheating grows as you go down.

| Rung | Checker | Examples |
|---|---|---|
| 1. Proved | Type checker, formal model, property test, compiler | TLA+ finds no counterexample; every past bug is a passing property test |
| 2. Same as a reference | Same input gives the same output as a trusted version | Ported code matches the old one on recorded inputs; game replays the same key taps to the same frames |
| 3. Measured | A number from a script | p50 ms, bytes, model loss, MRR on labeled queries, failing tests |
| 4. Diffed | Image, text, or structure diff against a target | Screenshot pixel diff is zero; 3D mesh distance under a limit |
| 5. Ranked by judges | Models compare outputs side by side, blind | A model council ranks our UI against two rival apps |
| 6. Scored by a judge | One model gives a 1 to 10 | "Rate this UI" |
| 7. You | A human looks | Not a loop. Find a rung above |

Prefer counting to rating. "Failing cases: 12" climbs better than "quality:
7/10", and zero is a natural stop. Don't call a judged rung a measured one:
the loop is only as trustworthy as its checker.

When the true signal is slow (a deploy, real users, reviews), climb a fast
rung now and check the slow one at the end.

## 3. Moves that make an opaque task climbable

Try these in order. Most fuzzy tasks give in to one of the first four.

1. **Find a reference.** An old version, a competitor, the original, a spec,
   a known-good output. Then the goal is "match it" (rung 2 or 4) or "beat
   it" (rung 5, judged side by side).
2. **Mine real cases.** Past bugs, support tickets, real queries from your
   own data, user complaints. Each becomes a case with an expected result.
   Then the score is the pass count.
3. **Make extremes into a benchmark.** Slow network, a huge thread, a weak
   device, a cold start. Each extreme becomes a measured case.
4. **Split taste into checks.** "Better UI" becomes contrast ratios, a
   spacing scale, touch target sizes, layout shift, plus a blind judge for
   what's left. Score each part.
5. **Synthesize more cases from real ones**, but hold out some real ones the
   loop never sees.
6. **Turn it into removal.** "Delete half the code without breaking
   anything": lines removed, with every test still green.
7. **Use a ratio with a floor.** "Compile 100x faster with less than 20%
   runtime cost": one score, one guard.
8. **Climb a cheap proxy, check the real thing.** Climb a fast benchmark,
   then confirm on the full one every few rounds.
9. **Ask what proves it, other than you or me.** A test, a user's action, a
   log line, a diff, a third party. That thing is the checker.

If nothing settles it, say so. Choices of preference or product direction
stay with the user. Offer to prototype the options so they can pick.

## 4. Write the climb card

```
Goal:        <one sentence, the outcome, not the process>
Rung:        <1-7 and the checker>
Score:       <one command that prints one number>  better = <higher|lower>
Baseline:    <the number now, median of N runs>   noise: <run-to-run spread>
Guards:      <checks that must stay green: tests, other metrics, budgets>
Held out:    <cases the loop never sees, checked at the end>
Frozen:      <files the agent must not edit: checker, cases, baseline, tests>
Changeable:  <what the agent may change>
Stages:      <optional: correct first, then faster, then smaller>
Stop:        <target> and at least <N> attempts, or <budget> spent,
             or <K> rejects in a row after trying a new approach
Ends as:     met | no change needed | blocked | stalled | out of budget
```

Stages ratchet the goal. A later stage never trades away an earlier one;
the earlier stage's score becomes a guard.

Fill each line from the repo or a run. Write "unknown" rather than guess. A
card with no baseline isn't ready.

## 5. Make it hard to cheat

A loop will find the cheapest way to move the number. Close the easy ones.

- **Freeze the checker.** The agent never edits the harness, cases,
  baseline, or tests. If the checker looks wrong, it stops and says so.
- **Count the work.** The score script also prints errors and how much work
  ran, so a fast no-op or a crash can't look like a win.
- **Guard the rest.** Pair every score with what it could trade away:
  correctness, runtime, bundle size, accessibility.
- **Hold out cases.** Report the held-out score at the end. A big gap
  between the two means it overfit.
- **Blind the judges.** For rungs 5 and 6, judges see labels, not model
  names or which version is new. Show pairs in both orders. Score against a
  reference, not in a vacuum. Use judges from more than one vendor, and add
  a fresh one at the end.
- **Leave an honest exit.** "The checker is wrong" and "I'm blocked" are
  allowed end states. Without them, a stuck loop games the score instead.
- **Check what passes easily.** A sudden big jump gets its diff read before
  it's kept.

## 6. Write the loop prompt

The prompt the user hands to `/loop`, `/goal`, or a long-running agent:

```
Goal: <goal>. Score: run `<command>`; <higher|lower> is better. Baseline <n>.
Each round: make one change, run the score and the guards, keep it only if
the score beats the noise and every guard passes, otherwise revert it all.
Log each round (hypothesis, change, before, after, kept or reverted) to
<log path>, outside git. Read the log before each round.
Never edit <frozen files>. If the checker seems wrong, stop and report it.
Don't stop at the first plateau: after <K> rejects in a row, try a different
kind of change. Stop when <stop rule>.
At the end, report how it ended, the baseline, the final score, the
held-out score, what blocked you, and the best idea you didn't try.
```

A blocker the loop reports is often the next climb: "the build takes 4
minutes" becomes "make the build faster".

Bold targets work. "Make it 100x faster" sends the loop after big changes
that "make it 20% faster" never would. Ask for empirical proof, not
argument.

## 7. Reply

The goal, the climb card, the loop prompt, and the weakest part of the setup
(the likeliest way to cheat, or the case most likely to overfit). Ask the
user to approve or adjust before anything runs.
