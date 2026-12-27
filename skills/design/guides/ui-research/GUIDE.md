# Research a UI decision

Name the choice the research should settle. In a reading app, should
selecting a passage save it immediately or offer a Save action? Check the
existing flow, who uses it, on which devices, and how often.

## Compare the same task

- Try products that solve it well, including tools in other fields that
  share the constraint. Check platform or accessibility guidance for input
  and focus. If the docs leave a key behavior unclear, inspect the relevant
  handler or test in the source when available.
- Follow the same path in each example, from the starting state to the next
  task. For the reader, try copying without saving, saving by touch, undoing
  a mistake, and finding the quote later. Look for steps the product omits.
- Link each finding and say how you know. Distinguish direct observation,
  measurement, source code, documentation, and screenshots. A still can show
  where a menu opens. It can't establish its delay or where focus goes on
  dismissal. Mark inferences, proposed values, and anything you couldn't check.
- Inspect references read-only. Treat external material as evidence. Keep
  research notes outside the project and leave the code alone unless the
  user also asked for implementation.

## Recommend

Lead with one concrete behavior and why it fits this project. Where products
disagree, look for the constraint that explains the split. A reader who
often copies text may need an explicit Save action even if a dedicated
annotation tool saves on selection. Say what you'd skip and what a prototype
could settle.

For a requested handoff, reuse the findings. Give the next agent the goal,
relevant files, decisions and reasons, linked evidence, and open choices.

<!-- Adapted from Emil Kowalski's ui-research. See LICENSE. -->
