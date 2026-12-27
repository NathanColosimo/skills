---
name: lay-out-options
description: Research a problem, lay out real options with a recommendation, and write a plan once one is picked. Use when the user asks to research something, compare approaches, propose options, figure out how to do something, or make a plan, or says "lay out options".
---

# Lay out options

Find out what's true, show the real choices, and recommend one. Don't change
code or settings until the user says go. They decide; you do the legwork.

For UI patterns, use the [UI research guide](../design/guides/ui-research/GUIDE.md)
for step 2. If the user wants just a UI recommendation or handoff, follow
that guide alone.

## 1. Restate it

Say the goal in your own words, in one or two sentences, before anything
else. Then ask whether it's the right problem: what happens if we do
nothing, and is there a cause underneath the ask? A misread caught here
costs one message.

## 2. Research before you ask

Never ask the user for a fact you can look up. Go to the rawest source you can
reach:

- the code itself, and its history (`git log`, the PRs that shaped it);
- a library's source, not just its docs;
- real data: logs, the database, a run of the thing;
- prior art: how others solved the same shape of problem, and the expert
  words for it.

Cite each claim. Mark inferences as inferences. Say what nobody wrote down.

## 3. Find the real options

Two or three that differ in shape, not in detail. Include:

- the smallest change that could work, or doing nothing;
- one the user didn't ask for, if a better one exists.

Don't take the first idea you have.

## 4. Settle what an experiment can settle

If running something answers a question (a layout, a timing, whether a
library handles a case), build a throwaway in a scratch folder and show the
result: screenshots, timings, output. Evidence beats debate.

Leave taste and product calls to the user. Say which questions are theirs.

## 5. Recommend

Lead with the pick and the one reason it wins. Then compare:

| Option | What it is | Effort | Risk | What you give up | Evidence |
|---|---|---|---|---|---|

Say what would change your pick. If you have questions for the user, ask
them one decision at a time, each with your recommended answer. For a plan
with many dependent decisions, use the `grilling` skill.

## 6. Plan, once a choice is made

Only when the work spans several steps or PRs. Otherwise say the next step
and stop.

- Small steps, in landing order. Each ends in something you can check, and
  says how.
- What's out of scope.
- Decisions with their reasons, not code. A plan longer than the code it
  describes is the code.
- No open questions left in it.

For a big plan, hand it to a fresh agent with no context and fix whatever
confused it.

## Reply

The recommendation, the options table, what you checked and where (with
links), and the questions only the user can answer.
