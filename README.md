# skills

My agent skills for Claude Code and Codex. Many are built on other people's
work; see [Attribution](#attribution) at the end.

| Skill | Say | What it does |
|---|---|---|
| `standards` | (automatic) | Code quality rules, with guides for TDD, diagnosing bugs, and simplifying. |
| `design` | (automatic) | UI research and design, web and product copywriting, component polish, and motion. |
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for me to merge. |
| `land` | "land" | Merges a finished PR, watches the deploy and production, and does the leftover chores. |
| `review-loop` | "review loop", "astra loop", "council" | Has other models review the change, answers their findings, and simplifies the result. |
| `pr-writing` | "file a PR" (and automatic for comments) | Writes branch names, PR titles, descriptions, and comments. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots until it's ready, and fixes real findings. |
| `catch-up` | "catch me up", "modernize" | Catches up on old work. Can force-push a rebase or close our superseded PR. Say "status only" for a briefing. |
| `stacked-prs` | "stacked PRs", "stack" | Creates, restacks, and merges GitHub's native stacked PRs with `gh stack`. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or thread, and keeps their credit. |
| `grilling` | "grill me" | Questions me about a plan in rounds until we agree on every decision. |
| `find-the-hill` | "find the hill" | Turns a fuzzy task into a score an agent can climb on its own, and writes the prompt. |
| `lay-out-options` | "lay out options" | Researches a problem, recommends one of a few real options, and plans the one I pick. |
| `retro` | `/retro` | Reviews a session and suggests changes that would make future ones better. |

## Guides

Guides are workflows that install only as part of their parent skill, so
they don't show up as skills of their own. They're my own edited copies of
other people's skills, trimmed and rewritten. They don't sync from upstream.
[Attribution](#attribution) lists where each one came from.

`design` and `lay-out-options` share a [UI research guide](skills/design/guides/ui-research/GUIDE.md)
for deciding how an interaction should work.

`design` keeps its layout and copywriting guidance local. For standalone
sites and new dashboards, the [frontend design guide](skills/design/guides/frontend-design/GUIDE.md#tasteskill-tools)
uses TasteSkill's compact release on demand. Its tools need Node 22+ and
a Chromium browser for responsive checks.

## Global instructions

`global/AGENTS.md` holds my global agent instructions: when to apply
`standards` and `pr-writing`, and how agents should format their responses.
Copy it to `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md` on each machine.

## Install

```bash
npx skills add NathanColosimo/skills -g -a claude-code -a codex -y
```

## Update

Moving from `modernize` to `catch-up`? Run the install command above to pick
up the new skill, then remove the old one on each machine.

```bash
npx skills remove modernize -g -a claude-code -a codex -y
```

Push changes here, then on each machine:

```bash
npx skills update -g -y
```

Edit this repo, not the installed copies. An update overwrites those.

Each skill has one job. When you edit one, cut before you add, and keep it
short enough to skim.

Each rule has one home. When a skill needs a rule that another one owns, it
points there instead of repeating it.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `review-loop` needs subagents on other providers' models. T3 Code provides
  them through `delegate_task`.

## Attribution

| Used in | Source | Author |
| --- | --- | --- |
| `full-send`, `full-stop`, `catch-up`, `takeover`, `babysit-pr` | [tstack](https://github.com/t3dotgg/tstack) | Theo Browne |
| `standards` | [untangle-codebase](https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md) | caldoai |
| `grilling`, `retro`, `standards` (`tdd`, `diagnosing-bugs` guides) | [mattpocock/skills](https://github.com/mattpocock/skills) | Matt Pocock |
| `standards` | [no-use-effect](https://github.com/factory-ai/factory-plugins/tree/master/plugins/typescript/skills/no-use-effect) | Factory |
| `standards`, `design` | [nando-skill](https://github.com/nandorojo/nando-skill) | Fernando Rojo |
| `design` (`frontend-design` guide) | [anthropics/skills](https://github.com/anthropics/skills) | Anthropic |
| `design` (`ui-research`, `emil-design-eng`, `animate`, `animate-expo`, `review-animations`, `improve-animations`, `find-animation-opportunities`, `break-ui` guides) | [skill](https://github.com/emilkowalski/skill), [skills](https://github.com/emilkowalski/skills) | Emil Kowalski |
| `design` (layout and copywriting), `standards` (UI checks) | [TasteSkill and Taste Copywriting](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0) | Leonxlnx |
| `stacked-prs` | [gh-stack skill](https://github.com/github/gh-stack/tree/main/skills/gh-stack) | GitHub |
| `stacked-prs` | [dsh-merging-stacked-prs](https://github.com/deepseek-ai/deepseek-harness/tree/main/.agents/skills/dsh-merging-stacked-prs) | DeepSeek |
| `pr-writing` | [What My Pull Requests Look Like Now](https://hugorcd.com/writing/what-my-pull-requests-look-like-now) and his `pr-writing` skill | Hugo Richard |
