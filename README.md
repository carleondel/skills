# skills

<p align="center">
  <img src="assets/mozart-opus-fast.png" alt="Right ear: Mozart (2x speed). Left ear: Opus 1m (Fast)." width="560">
</p>

## Skills

| Skill | What it does |
|---|---|
| [be-ambitious](skills/be-ambitious) | Rewrites a task into a *deeper* version of itself: what a top expert would do, the rawest source material, named methods, and an outside check that proves it right. Based on [Felix Rieseberg's essay on ambition](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). |
| [be-delusional](skills/be-delusional) | Pushes a task by an order of magnitude (10x-100x, delete half, cover everything, or prove it), locked to a hard invariant and a proof bar. Based on [a post by Lauren Tan (@poteto)](https://x.com/poteto/status/2126754224843473374). |
| [git-workflows](skills/git-workflows) | Conventional Commits, trunk-based branches, draft PRs/MRs, commit-driven release notes and SemVer tags. Asks before every write. |

The two `be-*` skills only rewrite your prompt and stop. They never run the rewritten task until you say so.

## Don't forget: install these from upstream

Not copied here on purpose, so they stay up to date. Install them straight from their authors:

| Skill | Use it for | Install |
|---|---|---|
| [impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary for agents: `polish`, `bolder`, `critique`, `audit`, plus a hook that catches AI slop on every UI edit. | `npx impeccable install`, then `/impeccable init` |
| [hallmark](https://github.com/Nutlope/hallmark) | Anti-AI-slop design for new pages, redesigns and audits, with real structural variety between pages. | `npx skills add nutlope/hallmark -g` |
| [socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) | Jane Street's tutor for learning a topic to mastery: diagnostic placement, a 0-5 skill map, spaced review and a final assessment. Trigger with "teach me", "quiz me", "drill me". | `npx skills add janestreet/agent_skills --skill socratic-tutor -g` |

For frontend work: impeccable + hallmark + be-ambitious. Deepen the same design task (start from the real sources, compare rendered screens, verify behavior) without adding features.

## Install

Claude Code plugin marketplace:

```text
/plugin marketplace add carleondel/skills
/plugin install carleondel-skills@carleondel-skills
```

Or with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add carleondel/skills
```

Or copy any folder under `skills/` into `~/.claude/skills/` (global) or `.claude/skills/` (per project).

## License

MIT
