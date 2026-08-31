# Overfitting

**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In machine learning, a model **overfits** when it stops learning the
underlying pattern in the data and starts memorizing the noise in the
specific examples it was trained on. You can see it directly in the
numbers: training accuracy keeps climbing toward 100%, while accuracy on
data the model has never seen — the thing you actually care about — peaks
and then gets *worse*. The model got better at the training set and worse
at the task.

The first-principles reason this happens: any finite dataset is a mix of
**signal** (the real, generalizable pattern) and **noise** (quirks specific
to those exact examples — a mislabeled row, a coincidental correlation, the
particular photographers who took the training photos). A model with
enough capacity and enough training time will eventually run out of signal
to fit and start fitting the noise instead, because from the inside, noise
and signal both just look like "patterns that reduce error." Nothing in the
training process tells the model which one it's chasing. The only way to
find out is to check performance on data it never saw.

This is not a machine-learning-specific phenomenon — it's a general law
about any system that adapts by minimizing error against a limited sample
of experience. Humans do it too, we just call it something else.

## Real-world example

**In esports:** a player grinds hundreds of games against the same three
training partners, or the same AI difficulty, or the same opponent in a
rivalry. Their win rate against *that specific pool* climbs steadily. But
some of what they're learning isn't the general skill — it's that
partner's specific habits, their favorite openings, the AI's exploitable
blind spot. Put that player into a real tournament against someone new, and
performance drops more than the training win rate predicted, because a
chunk of what they'd "learned" was noise specific to their training
partners, not signal about the game itself. Good coaches deliberately
rotate sparring partners and scrimmage opponents for exactly this reason —
it's the esports version of a held-out validation set.

**In business/strategy:** a company optimizes relentlessly against last
quarter's metrics or a narrow set of customer interviews, and gets very
good at serving that exact slice — while drifting away from what the
broader market actually wants. The metric goes up; the real thing it was a
proxy for goes flat or down.

**In coding:** writing code that passes every example in the test suite by
special-casing each one, instead of implementing the actual logic. Tests go
green, the code is still wrong the moment a new input arrives.

The tell is always the same shape: performance on what you've been
measuring yourself against keeps improving, while performance on the thing
you actually care about stalls or reverses. That gap is the signature of
overfitting, in ML or anywhere else.

## Today's exercise

Pick one thing you're currently training or optimizing — a game, a skill,
a piece of code, a business metric, a pitch you've rehearsed.

1. Name what you've actually been getting feedback from (your "training
   set"): specific opponents, a specific test suite, a specific audience,
   a specific metric.
2. Ask: is there a **held-out check** — a genuinely novel opponent, input,
   or audience — that you *haven't* calibrated against?
3. Run that check today, even briefly, and compare: does performance hold
   up outside your training set, or drop?
4. If it drops, that gap tells you exactly how much of your recent
   "improvement" was signal versus noise — and where to widen your
   training going forward.
