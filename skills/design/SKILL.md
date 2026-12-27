---
name: design
description: Research UI patterns, design or critique sites and apps, and build dashboards, landing pages, and portfolios. Use for layout, component polish, web and UI copywriting, animation on the web or in Expo/React Native, and stress-testing UI with realistic data.
---

# Design

Start with the project's design system, tokens, components, and vocabulary.
Read the matching guides in `guides/<name>/GUIDE.md`. Combine them when the
work calls for it. For a wording change alone, read only `copywriting`.
For a diff or PR, the review format in `standards` takes precedence over
individual guides' critique formats.

| Task | Guide |
| --- | --- |
| Research how other products handle an interaction and recommend what fits here | `ui-research` |
| Design or critique a site, dashboard, or app layout. Choose type and color or fix a generic-looking page | `frontend-design` |
| Write or edit website copy, navigation labels, button text, forms, or messages | `copywriting` |
| Polish a component or critique its interaction details | `emil-design-eng` |
| Build web animations and transitions | `animate` |
| Build gestures, transitions, press feedback, or haptics in Expo or React Native | `animate-expo` |
| Critique existing animation or motion code | `review-animations` |
| Audit a whole codebase's motion and plan improvements | `improve-animations` |
| Find places that should animate but don't | `find-animation-opportunities` |
| Stress-test UI with worst-case data, empty states, huge numbers, or other scripts | `break-ui` |

The motion guides share [animation standards](guides/review-animations/STANDARDS.md).

## Rules for every screen

- **Review the whole screen.** Look at the header, toolbar, and embedded
  controls together. Merge duplicate actions or clarify the difference.
  Cut headings, status lines, and borders that add no information. Keep
  essential actions in reach. Put occasional actions like reset or delete
  where people would look for them.
- **Keep controls beside what they change.** Show progress on the trigger
  ("Save" → "Saving…") without changing its size. Preserve the user's input,
  selection, and place through retries. Return focus when a dialog closes.
- **Distinguish first load, empty, and refresh.** On first load, reserve the
  final layout without fake values or actions that depend on missing data.
  Show an empty result as such. Keep the current result visible through a
  refresh, even if it fails.
- **Put errors next to what failed.** Keep them there until resolved. Use a
  toast only when there's no better place.
- **Try the changed flow.** Check narrow and wide layouts with realistic long
  text. Follow the main action through loading, failure, retry, and success
  where applicable. Check visible focus, keyboard navigation, and reduced
  motion where supported.
