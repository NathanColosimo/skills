# skills

My agent skills for Claude Code and Codex. Many are built on other people's
work; see [Attribution](#attribution) at the end.

| Skill | Say | What it does |
|---|---|---|
| `standards` | (automatic) | Code quality rules for writing, simplifying, reviewing, testing, and debugging code. Every other skill applies it. Includes the `tdd`, `diagnosing-bugs`, and `simplify` guides. |
| `design` | (automatic) | UI design, polish, motion, and landing pages. Routes to the guides in `skills/design/guides`. |
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for me to merge. |
| `land` | "land" | Merges a finished PR (through the merge queue if there is one), watches the deploy and production, closes related issues and PRs, and runs a retro only when something is worth fixing. |
| `review-loop` | "review loop", "astra loop", "council" | Challenges the design, checks fixes with other models, and simplifies the whole diff again after review. |
| `pr-writing` | "file a PR" (and automatic for comments) | Writes branch names, PR titles, descriptions, and comments. Titles say the purpose, descriptions open with In short, type, and risk, and private details stay out of public repos. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots until it's ready, and fixes real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides whether it should still exist. |
| `stacked-prs` | "stacked PRs", "stack" | Creates, restacks, and merges GitHub's native stacked PRs with `gh stack`. Restacks after squash merges. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or thread, and keeps their credit. |
| `grilling` | "grill me" | Questions me about a plan in rounds, with a recommended answer for each, until we agree on every decision. |
| `find-the-hill` | "find the hill" | Turns a fuzzy task into a goal an agent can hill-climb on its own: a score to push and a check it can't game. Ends with a prompt to send. |
| `lay-out-options` | "lay out options" | Researches a problem, lays out two or three real options with a recommendation, and writes a plan once I pick one. Changes nothing until then. |
| `retro` | `/retro` | Reviews a session and suggests changes to checks, instructions, skills, and tools that would make future sessions better. `land` uses it for its retro. |

The [review loop](skills/review-loop/SKILL.md) uses GPT-6.2 Astra at high reasoning. Council adds Claude Opus 5.5 at high reasoning.

## Guides

Guides are workflows that install only as part of their parent skill, so
they don't show up as skills of their own. They're my own edited copies of
other people's skills, trimmed and rewritten. They don't sync from upstream,
and each keeps its original license.

`design` uses [taste-skill](https://github.com/leonxlnx/taste-skill) for
landing pages. It's too large to copy, so `design` clones it into
`~/.cache/taste-skill` when it needs it.

## Global instructions

`global/AGENTS.md` holds my global agent instructions: when to apply
`standards` and `pr-writing`, and how agents should format their responses.
Copy it to `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md` on each machine.

## Install

```bash
npx skills add NathanColosimo/skills -g -a claude-code -a codex -y
```

## Update

Push changes here, then on each machine:

```bash
npx skills update -g -y
```

Edit this repo, not the installed copies. An update overwrites those.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `review-loop` needs subagents on other providers' models. T3 Code provides
  them through `delegate_task`.

## Attribution

| Used in | Source | Author |
| --- | --- | --- |
| `full-send`, `full-stop`, `modernize`, `takeover`, `babysit-pr` | [tstack](https://github.com/t3dotgg/tstack) | Theo Browne |
| `standards` | [untangle-codebase](https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md) | caldoai |
| `grilling`, `retro`, `standards` (`tdd`, `diagnosing-bugs` guides) | [mattpocock/skills](https://github.com/mattpocock/skills) | Matt Pocock |
| `standards` | [no-use-effect](https://github.com/factory-ai/factory-plugins/tree/master/plugins/typescript/skills/no-use-effect) | Factory |
| `standards`, `design` | [nando-skill](https://github.com/nandorojo/nando-skill) | Fernando Rojo |
| `design` (`frontend-design` guide) | [anthropics/skills](https://github.com/anthropics/skills) | Anthropic |
| `design` (`emil-design-eng`, `animate`, `animate-expo`, `review-animations`, `improve-animations`, `find-animation-opportunities`, `break-ui` guides) | [skill](https://github.com/emilkowalski/skill), [skills](https://github.com/emilkowalski/skills) | Emil Kowalski |
| `design` (landing pages) | [taste-skill](https://github.com/leonxlnx/taste-skill) | leonxlnx |
| `stacked-prs` | [gh-stack skill](https://github.com/github/gh-stack/tree/main/skills/gh-stack) | GitHub |
| `stacked-prs` | [dsh-merging-stacked-prs](https://github.com/deepseek-ai/deepseek-harness/tree/main/.agents/skills/dsh-merging-stacked-prs) | DeepSeek |
| `pr-writing` | [What My Pull Requests Look Like Now](https://hugorcd.com/writing/what-my-pull-requests-look-like-now) and his `pr-writing` skill | Hugo Richard |
