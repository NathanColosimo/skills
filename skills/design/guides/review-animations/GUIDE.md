# Reviewing animations

Review animation and motion code against a high bar. Motion that runs but
feels sluggish, starts from the wrong place, fires too often, or drops frames
is a regression. Flag by default; approval is earned.

This guide reviews motion only. Measure every animation in the diff against
[STANDARDS.md](STANDARDS.md), including its "Flag on sight" checklist, and cite its
exact values. A violation is a finding. When unsure whether motion feels right,
deleting it is often the best fix.

## Prefer fixes in this order

1. Delete the animation.
2. Reduce it: shorter, smaller, fewer properties.
3. Fix the easing.
4. Fix the origin: correct `transform-origin`, `scale(0.95)` with opacity
   instead of `scale(0)`.
5. Make it interruptible: keyframes to transitions, or a spring for gestures.
6. Move it to the GPU: layout properties to `transform`/`opacity`.
7. Make the timing asymmetric.
8. Polish: blur over a crossfade, stagger groups, `@starting-style` for entry,
   springs for elements that should feel alive.
9. Add reduced-motion and hover gating, and tune to the product's personality.

## Output

### 1. Findings table

One table, one row per issue. Cite `file:line`.

| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms ease-out` | `all` animates properties you didn't intend, off the GPU |

### 2. Verdict

Group any other comments by impact, highest first, and leave out empty groups:

1. Feel-breaking regressions: sluggish easing, motion from nowhere, animation
   on keyboard or high-frequency actions.
2. Animations to remove or cut down.
3. Performance: non-GPU properties, dropped frames, style recalculation.
4. Interruptibility and timing.
5. Origin, physical correctness, and cohesion.
6. Accessibility.

End with a decision:

- **Block** for any feel-breaking regression, animation on a keyboard or
  high-frequency action, `scale(0)` or `ease-in` on UI, or a non-GPU animation
  with an easy GPU fix.
- **Approve** when none of those remain, nothing obviously should be deleted,
  durations and easing are in range, interruptibility is handled where
  needed, and reduced motion is respected.

When you can't judge the feel from code, say so and recommend a slow-motion or
next-day check (see "Checking how it feels" in STANDARDS.md).
