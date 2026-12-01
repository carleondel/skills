---
name: be-ambitious
description: >
  Rewrite a task so it asks for expert-grade depth on the same goal, not more
  scope. Before rewriting, name the field, then say what a top practitioner
  would do that wasn't asked for, which raw primary material they would work
  from, which named methods and tools they would use, and which external check
  (not the user, not the model) would prove the result right. Then output the
  rewritten prompt and stop. USE WHEN: /be-ambitious, "be ambitious", "go
  deeper on this", "how would an expert do this", "raise the bar", "rewrite
  this prompt like a pro". NOT FOR: adding features, widening scope, or
  polishing a prompt's tone or length.
---

# Be ambitious

Most prompts ask for the competent version of a task. This skill asks for the
version a field-leading expert would produce, on the same goal and the same
scope.

The idea comes from Felix Rieseberg's essay
[How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/),
in the part he calls **Depth**: work the way the best person in the field
would. The reusable prompt he shares there opens with:

> I want a deeper version of this task, not a bigger one.

## Input

Use the text after `/be-ambitious`. If there is none, take the user's latest
request in the conversation. If there is no request at all, ask for the task
in one line and stop.

When the task lives in a codebase or dataset you can see, look at the relevant
files briefly first so the answers point at real things.

## The rule: deeper, not bigger

Keep the goal and the scope fixed. Raise the standard: better inputs, sharper
methods, an external check. If an idea adds a deliverable, a feature or a side
project, cut it.

## Answer four questions

Start by naming the field precisely ("SRE incident response", "B2B pricing",
"clinical pharmacology"). Then answer, naming concrete things, not categories:

1. **The expert move.** Two or three things a top practitioner would do here
   that the prompt doesn't ask for. Examples: state the decision the work
   feeds, check the base rate, reproduce before fixing, argue the other side.
2. **The raw material.** The primary source they would start from instead of
   a digest: the logs, not the bug report; the dataset, not the chart; the
   filing, not the news story; the methods section, not the abstract. Say
   where it lives if you know.
3. **Methods and tools.** Named techniques, libraries, commands or frameworks,
   with one line on why each fits.
4. **The outside check.** Something other than the user or the model that
   would show the result is right: a test suite, a benchmark, a reproduction,
   ground truth, a measurement, a reviewer, real user behavior. State what
   counts as pass and what counts as fail.

If you don't know the field well enough to answer one of these, say so. Never
invent a source or a tool.

## Rewrite and stop

Output the rewritten prompt in one fenced block, in the user's voice, ready to
paste. It starts from the raw material, uses the named methods, and ends with
the outside check and its pass criterion. Make it as long as it needs to be and
no longer.

Then stop. Offer in one line to run it. Do not start the task until the user
says so.
