# The Bitter Lesson

**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay distilling 70 years
of AI research into one uncomfortable observation: **methods that leverage
raw computation, combined with search and learning, consistently beat
methods that encode human knowledge and expert intuition directly into the
system.** He called it "the bitter lesson" because researchers keep
relearning it the hard way, generation after generation, and it's always a
little painful to accept.

The first-principles version: any time you hand-craft a feature, a rule,
or a heuristic based on what you (a human expert) believe matters, you are
betting your system's ceiling on the correctness and completeness of your
own understanding. But your understanding is small and fixed, while
compute and data available to a *general* learning method grow over time.
A clever hand-built feature is a local maximum. A general method that can
discover its own features from data has no ceiling except how much compute
and data you feed it.

This isn't "compute beats humans" as a slogan — it's a structural argument
about where the bottleneck sits. Hand-crafted knowledge caps out at the
depth of the person who crafted it. Search-and-learn systems cap out at
the resources you're willing to spend, which — thanks to Moore's-law-style
growth — keeps moving. Bet on the thing whose ceiling keeps rising, not
the thing whose ceiling is your own expertise.

The trap is that hand-crafted approaches almost always win *early*. They
give a quick, satisfying, interpretable boost. The general method looks
worse for a while, sometimes for years, until enough scale flips the
ranking permanently. Sutton's point is that researchers keep chasing the
early win and get bitten later when the scaled general method blows past
it.

## Real-world example

Chess engines in the 1970s-90s improved mainly through grandmasters
encoding opening theory, positional heuristics, and pruning rules by hand.
Deep Blue beat Kasparov in 1997 partly through this kind of engineered
knowledge plus brute-force search. It worked — but it was a local maximum.

Then AlphaZero (2017) threw almost all of that hand-crafted chess
knowledge away. It was given only the rules of the game and learned
everything else — evaluation, strategy, even openings — through
self-play and search. It didn't just match decades of grandmaster-encoded
engines; within hours of training it surpassed them, and it did so
using *general* algorithms (Monte Carlo tree search + a learned neural
evaluator) that also work, almost unmodified, for Go and Shogi. The
hand-crafted chess-specific knowledge that took decades to build turned
out to be a ceiling, not a foundation.

The same pattern shows up in speech recognition (hand-built phoneme rules
lost to statistical/learned models), computer vision (hand-designed edge
and feature detectors lost to learned convolutional features), and large
language models (hand-written grammar and parsing rules lost to models
that learn language structure directly from raw text at scale).

## Today's exercise

Pick one system you're currently building, coaching, or optimizing —
a piece of software, a training regimen, a team strategy, a personal
habit system.

1. List the **hand-crafted rules or heuristics** you've baked into it
   (if-this-then-that logic, "always do X in situation Y," a fixed
   playbook).
2. For each one, ask: *is this rule encoding something a more general
   process (search, iteration, learned feedback) could discover on its
   own, given enough reps and a good feedback signal?*
3. Pick the rule most worth testing. Today, replace it — even
   temporarily — with a general process: let data or repeated
   trial-and-feedback decide the answer instead of your fixed rule, and
   compare the outcome.

You're not proving hand-crafted knowledge is worthless — it often gives
you a fast, cheap starting point. You're checking whether it has quietly
become a ceiling you stopped questioning.
