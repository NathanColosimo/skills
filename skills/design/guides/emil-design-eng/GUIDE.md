# Design engineering

UI polish and component design, from Emil Kowalski's approach. Most of these
details go unnoticed one at a time. Together they decide whether an interface
feels right. When a feature works exactly the way someone assumes it will, they
move on without thinking about it. That's the goal.

Much of the polish is motion, and its rules live elsewhere:

- [../review-animations/STANDARDS.md](../review-animations/STANDARDS.md): when
  to animate, every value, the "Flag on sight" checklist, and how to check the
  feel. Read it for any polish or critique.
- [../animate/RECIPES.md](../animate/RECIPES.md): code for press feedback,
  tooltips that skip the delay after the first, entry without JavaScript,
  crossfade blur, `clip-path` effects, 3D depth, and drag to dismiss.

## Review format

When reviewing UI code, report findings as one markdown table, one row per
issue. Don't use separate "Before:" and "After:" lines.

| Before | After | Why |
| --- | --- | --- |
| No `:active` state on a button | `transform: scale(0.97)` on `:active` | Buttons should respond to a press |

## Building components people love

These come from building Sonner, the toast library, and apply to any
component.

1. **Make it easy to adopt.** No required hooks, context, or setup. Sonner is
   `<Toaster />` once and `toast()` anywhere.
2. **Defaults matter more than options.** Most people never customize. The
   default easing, timing, and look should already be right.
3. **Handle edge cases where nobody sees them.** Pause toast timers while the
   tab is hidden. Fill the gaps between stacked toasts with
   pseudo-elements so the stack stays hovered. Capture the pointer during a drag.
4. **Match motion to the personality.** A playful component can bounce. A
   dashboard should be crisp and fast.
5. **Make the docs interactive.** Let people try the component before they
   install it, with code they can copy.
