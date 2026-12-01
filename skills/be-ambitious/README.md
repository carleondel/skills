# be-ambitious

<p align="center">
  <img src="../../assets/mozart-opus-fast.png" alt="Right ear: Mozart (2x speed). Left ear: Opus 1m (Fast)." width="480">
</p>

Give it a task and it rewrites the prompt to ask for the version a top expert
would produce: same goal, same scope, much higher standard.

## Origin

Based on the **Depth** idea from
[How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
(October 2026) by [Felix Rieseberg](https://felixrieseberg.com/), engineering
manager at Anthropic leading engineering for Claude.ai, Cowork and Claude Code
Desktop, and long-time co-maintainer of Electron (previously Notion, Stripe and
Slack). The essay splits ambition into Speed, Altitude, Depth and Range, and
shares a "deeper, not bigger" prompt that this skill turns into a repeatable
workflow.

## What it does

1. Names the field.
2. Says what a top practitioner would do that you didn't ask for.
3. Names the raw primary material they'd start from.
4. Names the specific methods and tools.
5. Names an outside check (not you, not the model) and its pass criterion.
6. Rewrites your prompt to ask for exactly that, then stops.

## Examples

```text
/be-ambitious Summarize the latest research on intermittent fasting.
/be-ambitious Find out why our checkout page got slower last week.
```

## Pairs well with

For frontend work, run it with [impeccable](https://github.com/pbakaus/impeccable)
and [hallmark](https://github.com/Nutlope/hallmark): deepen the same design task
(start from the real sources, compare rendered screens, verify behavior)
without adding features.
