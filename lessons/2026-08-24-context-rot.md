# Context Rot

**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

It's tempting to think of an LLM's context window as a hard wall: below the
token limit, the model "sees everything" equally well; hit the limit, and it
suddenly doesn't. That's not how it actually behaves. Performance degrades
gradually as context grows, well before you hit any limit — a phenomenon
often called **context rot**.

The first-principles reason is baked into how attention works. At every
layer, a transformer computes attention as a weighted comparison between the
current token and *every other token* in the context — a softmax over
relevance scores. As the context grows, three things happen at once:

1. **More candidates compete for the same attention budget.** The softmax
   distribution has to spread itself over more items, so the weight any
   single relevant token gets shrinks, even if it's just as relevant as it
   was in a short context.
2. **Signal-to-noise drops.** A 500-token conversation might have 50 tokens
   that matter for the current step. A 50,000-token conversation might still
   have only 50 tokens that matter — but now they're needles in a much
   bigger haystack, and the model has to *find* them before it can use them.
3. **Position and recency biases compound.** Models are trained on far more
   short sequences than extremely long ones, so their learned attention
   patterns are calibrated for shorter distances. Information buried in the
   middle of a long context is measurably harder for the model to retrieve
   than information near the start or the end — the "lost in the middle"
   effect.

None of this shows up as an error message. It shows up as the model quietly
getting worse: forgetting an instruction from 40 turns ago, re-doing work it
already did, blending two similar-but-different requirements together. The
window didn't overflow — the *signal* got diluted.

## Real-world example

This is exactly why long-running coding-agent sessions degrade even when
they're nowhere near the token limit. Early in a session, an agent given a
single clear task performs well — short context, high signal density. Thirty
tool calls later, that same context is packed with old file reads, dead-end
attempts, and resolved tangents. The instruction from message 3 is still
technically "in the window," but it's now competing with thousands of tokens
of noise for the model's attention, and mistakes creep in — not because the
model got dumber, but because the effective signal-to-noise ratio collapsed.

It's the same reason experienced practitioners of any long-context tool
(this one included) periodically summarize and compact: trimming irrelevant
history isn't just about fitting under a limit, it actively *improves*
answer quality by raising the fraction of tokens that matter.

The same principle shows up outside AI, too: a meeting with fifteen agenda
items produces worse decisions per item than a meeting with three, even if
everyone technically "has time" to discuss all fifteen — attention is the
scarce resource, not the clock.

## Today's exercise

Pick one long-running AI conversation or agent session you have open right
now (or the next one you start today):

1. Before your next request, count roughly how many "dead" turns are in the
   context — old file dumps, resolved side-quests, superseded instructions
   that no longer apply.
2. Manually restate your actual current goal in one dense sentence, as if
   briefing someone who's seen none of the history.
3. Start a fresh session (or explicitly summarize/compact) using only that
   one sentence plus the 2-3 pieces of prior output you actually still need,
   and compare the quality of the next response against what the bloated
   session was producing.

If the fresh, dense context produces a noticeably sharper answer, that gap
*is* context rot made visible — and it's a signal to build "periodically
re-brief" into how you use these tools, the same way you'd periodically
re-focus a meeting agenda.
