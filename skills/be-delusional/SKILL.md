---
name: be-delusional
description: >
  Rewrite a tame, incremental task into an order-of-magnitude version of it:
  10x-100x on a metric, deleting half of something, covering every case
  instead of one, or proving instead of spot-checking. Every escalation is
  locked to a hard invariant and an objective proof bar, with an honest floor
  if the full target is impossible. Outputs the rewritten prompt and stops.
  USE WHEN: /be-delusional, "be delusional", "10x this", "100x this", "push
  this way harder", "make this prompt more aggressive". NOT FOR: routine
  mechanical edits, scope creep, or tasks that need a minimal conservative
  patch.
---

# Be delusional

Inspired by [Lauren Tan (@poteto)](https://x.com/poteto/status/2126754224843473374):

> your prompts should feel a little delusional
>
> - make this 100x faster
> - delete half the codebase without breaking anything
> - turn every bug we've ever fixed into a property test
> - find all implicit invariants, formally prove them or find counterexamples

A "make it a bit faster" prompt gets a small tweak. A "make it 100x faster"
prompt can't be met by tuning, so it forces profiling, a different algorithm,
and removing whole layers. Landing a third of the way to 100x still beats
hitting a 20% goal. That only holds if the wild target is tied to something
that can't break and to a check that can't be faked.

## Input

Use the text after `/be-delusional`. If there is none, take the user's latest
request in the conversation. If there is no request at all, ask for the task
in one line and stop.

When working in a codebase, check the relevant code, benchmarks, tests or git
history first so the target starts from a real baseline number.

## Rules

- **Same axis, bigger number.** Escalate the dimension the task already cares
  about (speed, size, cost, coverage, reliability, rigor). Never add
  unrelated features.
- **Wild target, fixed invariant.** Pair every extreme goal with a guardrail
  that can't move: "no behavior changes", "zero test regressions", "prove it
  or show a counterexample". Without it the target invites vandalism.
- **Falsifiable only.** No "world-class" or "dramatically better". Use
  numbers (`10x`, `-50%`, `0 remaining`), universal scope (`every`, `all`),
  or formal criteria.

## Answer four questions

1. **The tame ceiling.** What small improvement is the request quietly
   settling for, and what local tweak would it produce?
2. **The lever.** Pick the escalation that fits best (two at most) and state
   the new target:
   - **10x-100x** on a measurable metric: latency, throughput, memory, cost,
     build time, bundle size, tokens.
   - **Subtraction**: remove 50%+ of the code, config, dependencies or steps
     while keeping every required behavior.
   - **Sweep everything**: turn every past bug, endpoint, flag or case into a
     permanent automated check instead of fixing one.
   - **Proof**: extract the implicit invariants, then verify, fuzz or find a
     concrete counterexample for each.
3. **The invariant.** What must stay true so the push can't cheat by dropping
   edge cases, weakening tests or breaking callers?
4. **The proof bar and the honest floor.** Which measurement, test run, diff
   stat or counterexample search proves success? If the full target hits a
   real wall (physics, algorithmic bound, architecture), what evidence shows
   where the true ceiling is, so the work stops at a verified win rather than
   a faked one?

## Rewrite and stop

Output the upgraded prompt in one fenced block, punchy and in the user's
voice, ready to run. It must state the target, the baseline to measure from,
the invariant, and the proof bar (including proving the ceiling if the target
is out of reach).

Then stop. Offer in one line to run it. Do not start the task until the user
says so.
