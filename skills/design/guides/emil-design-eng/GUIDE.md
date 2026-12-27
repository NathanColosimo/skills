# Design engineering

Try the interaction twice in a row. Look for a moving target, a lost
selection, or a delay that felt fine on the first try. For motion, read the
[animation standards](../review-animations/STANDARDS.md). The
[web recipes](../animate/RECIPES.md) cover press feedback, tooltips, entry,
crossfades, reveals, 3D depth, and drag to dismiss.

For a standalone design critique, put the most disruptive issue first.
Use one row per issue.

| Before | After | Why |
| --- | --- | --- |
| A menu closes as the pointer crosses a gap | Extend the hover area across the gap | The pointer can reach the submenu |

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
