# Building animations

Use this to turn a request for motion into an implementation on the web. For
React Native, use the `animate-expo` guide. To critique existing motion, use
the `review-animations` guide. To audit a whole codebase, use the
`improve-animations` guide.

Every curve, duration, and spring config comes from
[../review-animations/STANDARDS.md](../review-animations/STANDARDS.md)
(STANDARDS below). Read it first, and never make up a value because it looks
familiar.

Make the call yourself. Don't offer a menu of motion options; state your
reasoning in one line and write the code.

## Steps

Go in order. Steps 1 and 2 sometimes end with no code at all. That's a correct
result, and animating something that shouldn't animate is the worst mistake
here.

1. **Should it animate at all?** Use "Should it animate?" in STANDARDS. If the
   request fails, say so and offer the alternative without motion, like an
   instant state change or a static affordance.
2. **What is it for?** Name a purpose from the list in STANDARDS. If you can't,
   don't build it. Data the user is reading or acting on should not move for
   style: a mouse-tracking effect belongs on a marketing page, not on a graph
   in a banking app.
3. **Pick the tool** from the table below. Use the cheapest one that works.
4. **Pick the properties, easing, and duration, or a spring,** from STANDARDS.
   If the codebase already has easing or duration tokens, use them. Don't add a
   second system.
5. **Handle interruption and exit.** See "Interruptibility" and "Asymmetric
   timing" in STANDARDS.
6. **Add reduced motion and hover gating** with the animation, not later. See
   "Accessibility" in STANDARDS.
7. **Check it** against "Flag on sight" in STANDARDS before you finish.

## Pick the tool

Go down the table and stop at the first row that fits.

| Need | Tool |
| --- | --- |
| Hover, press, color, or a state toggled by a class or attribute | **CSS transition** |
| An entry animation on mount, with no JS state | **CSS `@starting-style`** |
| Fixed motion that must stay smooth while the page is busy loading | **CSS animation** (runs off the main thread) |
| Control from JS with CSS performance, no library | **WAAPI** (`element.animate()`) |
| Springs, layout animations, exit animations, gesture-driven values | **Motion** (`motion.dev`) |

If the task is really a component (a toast, drawer, command menu, dropdown),
use a component library instead of building it by hand. Hand-built versions
end up as a `<div>` dropdown with no focus management.

## Recipes

[RECIPES.md](RECIPES.md) has ready implementations for: button press,
dropdown, tooltip, modal, drawer, toast, accordion, staggered entrance,
hold-to-confirm, tab indicator, scroll reveal, drag-to-dismiss, crossfade
blur, comparison slider, and 3D depth. When the request matches one, start from the recipe.

## What to report

Write the code. Then add a few lines:

- **The decision:** how often the user sees it and the purpose you named. If
  you rejected part of the request, say which part and why.
- **The ingredients:** tool, properties, curve, and duration or spring config,
  one line each.
- **What to check by eye:** when the result depends on feel you can't judge
  from code, say so and list the checks that apply from "Checking how it feels"
  in STANDARDS. Gestures always need a real device.

Keep it short. The code is the deliverable.
