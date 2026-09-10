# Overfitting vs. Generalization
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In machine learning, a model is trained on a set of examples and then judged
on examples it has never seen. A surprising, common failure mode is a model
that gets *near-perfect* scores on the training data but performs badly on
new data. This is called **overfitting**: instead of learning the underlying
pattern, the model memorized the noise and quirks specific to the training
set — including things that were pure coincidence.

**Generalization** is the opposite property: the model extracted the real,
transferable structure, so it performs well on inputs it has never
encountered.

Why does this happen, from first principles? Any finite set of examples is
consistent with many possible underlying rules — some general and robust,
some narrow and coincidental. A model with enough capacity (enough free
parameters) can always find a rule that fits the training examples exactly,
including their noise. Nothing in "fit the data I was shown" forces the
model to prefer the rule that's actually true versus the rule that's merely
compatible with what it saw. Left unchecked, optimization will happily fit
the noise, because the noise is part of the training signal too and fitting
it always looks like "improvement" on that data. The fix in ML — holding
out a separate test set, adding regularization, preferring simpler models —
all boil down to one principle: **your training signal is not your target;
your target is performance on things you haven't seen yet, so make it
answer for that in some way it can't fake.**

This isn't a metaphor borrowed from ML — it's the same statistical trap any
system faces (including a human brain) when it has more freedom to fit
patterns than the data has real signal to justify.

## Real-world example

A student prepping for an exam by memorizing the answer key to last year's
practice test will score perfectly on *that* test but badly on the real
exam, because the questions differ even though the topic doesn't — they
overfit to the specific test rather than learning the subject.

The esports parallel: a player who drills against one specific opponent's
replay pack until they can predict every move that opponent makes has
overfit to that opponent. They'll crush a rematch and then get blindsided
by anyone else, because what they learned was "this individual's
tendencies," not "sound decision-making under this class of situation."
The generalizing version of the same practice time is drilling against
varied opponents/scenarios so the pattern learned is the transferable one
(how to react to an aggressive push in general), not the memorized one
(what this one player does on turn 4).

It also shows up in coaching and hiring: a coach who tunes a game plan
around one narrow set of past game tapes risks a plan that "wins" the
review session but breaks against anyone who doesn't play like the tape.
An interview process tuned to score well on last year's successful hires
(fitting their specific resume quirks) rather than the traits that
actually predicted success will pick lookalikes, not future performers.

## Today's exercise

Pick one thing you're currently "training" on — studying a subject,
practicing a game mechanic, iterating on a hiring/game-plan process, tuning
a personal habit system.

1. Ask: **what have I actually been getting my feedback from?** A fixed set
   of practice problems? One opponent? One dataset? One person's approval?
2. Identify one place your "training data" might be narrower than the real
   target you care about (e.g., you've only played one map, one class of
   opponent, one type of test question).
3. Deliberately introduce **one held-out case** today — an example, matchup,
   or scenario you haven't practiced against — and test yourself on it
   *before* practicing on it.
4. Write one sentence: did your performance transfer, or did it reveal that
   you'd been memorizing rather than generalizing?
