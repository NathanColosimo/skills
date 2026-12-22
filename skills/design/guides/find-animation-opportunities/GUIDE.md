# Finding animation opportunities

Search an interface for places that should animate but don't, and propose an
exact recipe for each. This guide proposes; it doesn't implement, and it
doesn't review existing motion. For that, use the
[review-animations guide](../review-animations/GUIDE.md) or the
[improve-animations guide](../improve-animations/GUIDE.md).

The starting point is Emil Kowalski's
["You Don't Need Animations"](https://emilkowal.ski/ui/you-dont-need-animations):
often the best animation is none. Expect to reject most candidates. A short
list of strong suggestions beats a long wishlist.

## Rules

1. **Don't change source code.** To build a suggestion, follow the
   improve-animations guide to write a plan for it, or hand the recipe to any
   agent.
2. **Every suggestion passes the whole gate below.**
3. **Suggest at most 5-7 for a whole app,** fewer for a single view, ordered by
   impact.

## The gate

Every candidate must pass all four questions, in order. Record each answer for
the report. The tables are in
[../review-animations/STANDARDS.md](../review-animations/STANDARDS.md).

1. **How often is it seen?** Use "Should it animate?" in STANDARDS.md.
2. **What is the purpose?** Name one from the purpose list in STANDARDS.md. If
   you can't, reject it.
3. **Can it stay within budget?** It must work within the durations in
   STANDARDS.md (UI under 300ms). If it only works slow and showy, reject it.
4. **Does motion help here?** Decoration hurts functional, information-dense
   UI. A mouse-tracking effect is fine on a marketing page; on a chart in a
   banking app, no animation is better. Don't move data the user is trying to
   read or act on.

## Where to look

Each has a recipe in [../animate/RECIPES.md](../animate/RECIPES.md) or a rule in
STANDARDS.md. Take the suggested motion from there.

**Missing feedback**

- Pressable elements with no `:active` state.
- Destructive actions confirmed with a plain click, where holding to confirm
  would prevent slips.

**State that jumps**

- Content that swaps, appears, or vanishes instantly (conditional renders,
  route content, expanding sections).
- Accordions that snap open.
- List items added or removed with no transition, in a list that isn't used
  constantly.

**No sense of where things come from**

- Panels, popovers, and menus that appear with no link to their trigger.
- Toasts and sheets that leave a different way than they came.

**Group entrances**

- A grid or list that pops in all at once, on a page seen occasionally.

**Gestures**

- Draggable or swipeable elements that snap with no physics.

**Rare moments**

- First run, empty states, success, and celebration shown flat. These are the
  only places for bounce, generous stagger, or a longer beat.

Useful searches: conditional renders with no transition (`{isOpen &&`,
`display: none` toggles), `onClick` handlers on elements with no `:active` or
transition styles, `details` and accordion markup, drag handlers, `.map(`
renders of lists that gain items, and empty-state and success components.

## Steps

1. **Recon.** Find the stack, the motion libraries, and the existing easing and
   duration tokens. Suggestions extend these instead of adding new ones. Judge
   the product's personality: a crisp dashboard gets fewer, subtler
   suggestions than a playful app. Note roughly how often users see each
   surface.
2. **Search** every category above. Each one either produces candidates with
   `file:line` evidence or is cleared.
3. **Gate** every candidate through all four questions.
4. **Report** in the format below. If nothing passes, say so. That's a good
   result.

## Output

### 1. Opportunities

One row per suggestion that passed, ordered by impact:

| # | Location | Today | Purpose | Frequency | Suggested motion |
| --- | --- | --- | --- | --- | --- |
| 1 | `Toast.tsx:41` | New toasts appear instantly | Preventing a jarring change | Occasional | Enter with `@starting-style`: `opacity: 0; translateY(100%)` to settled, `transition: 400ms ease`, exit the same edge |
| 2 | `Button.tsx:18` | No press feedback | Feedback | Tens a day | `:active { transform: scale(0.97) }`, `transition: transform 160ms ease-out`, subtle enough for its frequency |

Give exact values in every "Suggested motion" cell: the curve, the duration,
the properties, the reduced-motion handling, and the hover gating, from
STANDARDS.md.

### 2. Rejected candidates

List 2-5 places you considered and rejected, each with the gate question that
ruled it out:

- `CommandMenu.tsx:12`, command palette open and close. Rejected: keyboard
  action, 100+ times a day.
- `Chart.tsx:88`, animated line drawing on an analytics chart. Rejected: data
  the user is reading.

### 3. Verdict

One short paragraph: how much motion this interface needs, whether it's
already close, and which suggestion matters most. To build any row, write a
plan for it with the improve-animations guide.

When you can't judge the feel from code alone, say so instead of guessing.
