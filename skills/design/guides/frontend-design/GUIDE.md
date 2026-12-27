# Frontend design

Identify who's here and what they need to decide or do. Gather the actual
images, work samples, or data. Write the [copy](../copywriting/GUIDE.md)
before sizing the layout. If the words are approved, design around them.

## Choose what leads

- **Public page.** Keep the offer and next step together. Lead with the
  strongest example. For software, show the result someone can get.
  For a portfolio, show the work and make the person's role, credits, and
  contact easy to find. Each later section should answer a new question
  with evidence. Stop when the visitor can decide.
- **Product or dashboard.** Open on the work. If the task is to resolve
  an overdue invoice, put the amount, due date, and next action together.
  A summary above the list earns its space if it helps choose which invoice
  to open. Keep units, date range, and active filters with the figures they
  qualify. Show the effect of an edit where the user made it.

## Compose for the content

- Align comparable values in columns. Pair a preview with its controls.
  Use a grid of cards when people browse a collection, like an album library.
- Take color and type cues from the identity, work, or materials. Give one
  element the strongest contrast. Use one or two type families with clear
  roles and keep paragraphs to about 80 characters per line or less.
- If every heading needs an eyebrow, accent word, number, or divider, fix
  the grouping and spacing first. Number headings only when order matters.
- Compose the phone view around the same decision. Reorder supporting detail,
  choose a crop that preserves the subject, and let sections grow with text.
  Try the real headline before tightening type or forcing line breaks.

Zoom out. Can you still tell what matters first? If swapping the logo would
make the page fit a competitor, bring the most distinctive work, photograph,
or interaction forward. Use original or licensed assets and retain credits.
At full size, check crops, line breaks, contrast, and access to the main
action, including between breakpoints.

## TasteSkill tools

Use the compact [TasteSkill 2.6.0 release](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/design-taste-frontend-2.6.0.zip)
for new layouts on standalone sites, portfolios, and web dashboards without
a design system. For work inside an existing product, or if the tools are
unavailable, use the guidance above.

Verify the ZIP against the [release checksums](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/SHA256SUMS.txt)
before extracting it once under `~/.cache/design-taste-frontend/2.6.0/`.
Let `<skill>` be the extracted `design-taste-frontend` folder. Use Node 22+
from the project. Keep generated `.taste-skill/` files out of the change.

1. Run `node "<skill>/scripts/style.mjs" <kind> "<brief>"`. Choose `site`,
   `place`, `product`, `portfolio`, `software` (marketing), or `dashboard`
   (working tool). Use only public English or German facts without names or
   shell syntax. Describe available material with `--media`, e.g. `--media photo`.
2. Shortlist layouts that fit. Repeat with `--from id,id,... --start --type`.
   In Chrome or Edge, add `--title "Heading"` to test the real headline.
   Read the guide the tool names. Adapt the result to the brief and stack.
   Keep the license with any fonts you use.
3. With a Chromium browser, run `node "<skill>/scripts/look.mjs" "<page>" --kind <kind>`
   on trusted local HTML or a loopback URL only. Inspect the screenshots
   and report in `.taste-skill/look/`. For a flow on trusted offline HTML,
   see `--help` for `--task`. Keep the checks local and avoid live submissions.

<!-- Modified from anthropics/skills (skills/frontend-design), Apache-2.0. See LICENSE.txt. -->
