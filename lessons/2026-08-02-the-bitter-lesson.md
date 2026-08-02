# The Bitter Lesson
**Category:** AI &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay distilling 70 years
of AI research into one uncomfortable observation, now known as **the
bitter lesson**: general-purpose methods that leverage computation —
search and learning — beat methods built on hand-engineered human
knowledge, and they beat them by a wider margin every year, because
compute gets cheaper while human cleverness doesn't scale.

It's "bitter" because it keeps disappointing the same way. Researchers
spend years encoding what they know about a domain — chess heuristics,
grammar rules for language, hand-tuned features for vision — and it works,
for a while. Then someone throws a general learning algorithm at more
data and more compute, with almost none of that domain knowledge baked
in, and it wins. Not narrowly — decisively, and the gap widens as compute
keeps getting cheaper.

The first-principles reason: hand-engineered knowledge is a **fixed
injection of what you already understand**. It has a ceiling, because it
can't discover anything you didn't already know to encode. A general
method that searches or learns has no such ceiling — it keeps improving
as you feed it more computation, because the thing doing the discovering
scales, not just the thing being discovered. Short-term, encoding your
own insight wins, because you're smarter than a system before it's been
trained. Long-term, you lose, because your insight is a constant and
compute is not.

This isn't only a lesson about AI research budgets. It's a lesson about
where to put effort when you're building anything: a codebase, a training
plan, a strategy. **Ask whether the thing you're building improves with
more reps/data thrown at it, or whether it's a hard-coded answer to
today's problem that will need replacing the moment conditions change.**

## Real-world example

Chess is the cleanest case. For decades, top engines like Deep Blue won
through brute-force search *plus* thousands of hand-tuned heuristics about
what a good position looks like — knowledge grandmasters and engineers
had encoded by hand. It worked, and it beat humans. Then AlphaZero (2017)
was given the rules of chess and nothing else — no opening theory, no
human evaluation heuristics — and trained itself through self-play. Within
hours it was playing moves grandmasters didn't recognize, and it beat the
best hand-tuned engines. It didn't know more chess facts; it had a system
that kept improving as you gave it more compute, with no ceiling imposed
by what a human had thought to encode.

Speech recognition tells the same story: hand-built phoneme and grammar
rules were overtaken by statistical models trained on data, which were in
turn overtaken by deep learning trained on more data and more compute.
Same arc, different decade.

The esports parallel: a scripted "hard-read" strategy — a memorized
counter to one specific opponent tendency — wins fast, but it's brittle;
it only works until that opponent (or the meta) changes. A player who
instead drills a *general decision framework* (how to read spacing, how
to weight information under uncertainty) improves every time they put in
reps, against any opponent, because the thing getting better is the
underlying process, not a memorized answer.

## Today's exercise

Look at something you're currently working on — code, a coaching plan, a
game strategy, a study method.

1. Find **one place where you've hard-coded a rule** based on what you
   currently know (a special-case in code, a memorized build order, a
   fixed script for a coaching scenario).
2. Ask honestly: if you 10x'd the reps, data, or compute behind this,
   would it get better on its own — or does it just sit there, correct
   until the world moves and it becomes wrong?
3. If it's the second kind, spend today replacing it — even partially —
   with something more general: a decision rule instead of a memorized
   answer, a test-driven approach instead of a special-cased fix, a
   principle you can apply to matchups you haven't seen yet instead of
   one you've drilled for a specific opponent.
4. Write one sentence naming what you replaced and what it now scales
   with (more data? more reps? more compute?) instead of what fixed
   knowledge it depended on before.
