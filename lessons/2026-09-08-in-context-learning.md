# In-Context Learning

**Category:** AI &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

When you give an LLM a few examples inside your prompt and it picks up the
pattern — without any retraining, any gradient update, any change to its
weights — that's **in-context learning (ICL)**. It's one of the strangest
and most useful properties of large language models, and understanding *why*
it works changes how you prompt.

First principles: a language model's only job is to predict the next token
given everything before it. Its weights are frozen at inference time — your
prompt cannot change them. So when a model "learns" a new task from three
examples you just typed, no learning in the training sense is happening.
What's actually happening is closer to **pattern completion under
uncertainty**: the examples narrow down, among all the tasks the model
learned during training, which one you're asking for and what output
distribution is expected. You're not teaching it a new skill; you're
pointing at a skill (or blend of skills) that's already latent in the
weights and disambiguating the format, tone, and boundaries of the answer.

This is why ICL is sensitive to things that would be irrelevant if real
learning were happening:

- **Order of examples** matters — recency and primacy effects show up,
  because the model is doing next-token prediction over a sequence, not
  building a stable internal representation.
- **Label correctness sometimes matters less than you'd think.** Some
  research has found models can still perform reasonably with a few
  intentionally wrong labels in the examples, because a lot of the benefit
  comes from establishing the *format* and *task boundary*, not from each
  example being a correct training signal.
- **More examples helps only up to a point**, then flattens or even hurts,
  because you're consuming context budget and adding noise to what's
  actually a disambiguation signal, not a training set.

The practical reframe: a few-shot prompt is not a mini training run. It's a
pointer into the model's existing capability space, plus a specification of
output format. Once you think of it that way, you stop trying to "teach" the
model something totally novel with 3 examples (that requires fine-tuning or
RAG with real information) and start using examples for what they're
actually good at — showing exact format, edge-case handling, and tone.

## Real-world example

Say you want an LLM to convert messy customer feedback into a structured
JSON ticket with `severity`, `category`, and `summary` fields. Zero-shot,
you'll get inconsistent field names, inconsistent severity scales (some
runs "high/medium/low", others "1-5"), and inconsistent summary length.

Give it two examples showing the exact schema, one edge case (feedback with
no clear severity, showing how you want it defaulted), and one showing the
summary length you want — and format consistency jumps dramatically, even
though you haven't added any new *knowledge* about customer feedback the
model didn't already have. You disambiguated the task, not taught the
model to read.

This is also why "prompt injection via few-shot poisoning" is a real attack
surface in production LLM apps: if an attacker can get even one adversarial
example into your few-shot context (via a shared prompt template, a
retrieved document used as an example, etc.), they can shift the model's
output distribution for every subsequent call — without touching your model
or your training data at all.

## Today's exercise

Pick one task you currently do zero-shot with an LLM (a summary format, a
data extraction task, a code style, a tone of voice) where the output is
inconsistent between runs.

1. Run it zero-shot 3 times, note exactly what varies (format, length,
   labels, edge-case handling).
2. Write 2-3 few-shot examples that fix *only* those specific
   inconsistencies — don't pad with generic examples.
3. Include one deliberate edge case in your examples (an ambiguous or
   minimal input) showing exactly how you want it handled.
4. Re-run 3 times. Confirm the variance you identified in step 1 is gone.

If it isn't gone, the problem probably isn't the number of examples — it's
that your examples don't actually disambiguate the specific thing that was
varying. Fix the examples, not the count.
