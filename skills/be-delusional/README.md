# be-delusional

Give it a tame task and it rewrites the prompt with an order-of-magnitude
target (10x-100x, delete half, cover everything, or prove it), locked to a hard
invariant and an objective proof bar.

## Origin

Based on [this post by Lauren Tan (@poteto)](https://x.com/poteto/status/2126754224843473374):

> your prompts should feel a little delusional
>
> - make this 100x faster
> - delete half the codebase without breaking anything
> - turn every bug we've ever fixed into a property test
> - find all implicit invariants, formally prove them or find counterexamples

## What it does

1. Names the modest ceiling the request is settling for.
2. Picks the lever: 10x-100x, subtraction, sweep everything, or proof.
3. Sets the invariant that can't break.
4. Sets the proof bar, plus an honest floor if the full target is impossible.
5. Rewrites your prompt, then stops.

## Examples

```text
/be-delusional Make the test suite a bit faster.
/be-delusional Clean up our config files.
```
