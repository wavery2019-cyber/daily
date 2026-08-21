# Overfitting vs. Generalizing
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

In machine learning, a model "overfits" when it gets excellent scores on the
data it was trained on but falls apart on new data it hasn't seen. It didn't
learn the underlying pattern — it learned the specific quirks, noise, and
coincidences of that one dataset, and mistook them for the rule.

The first-principles reason this happens: a model has a certain amount of
capacity (parameters, rules, degrees of freedom) and the training data has a
certain amount of real signal plus some amount of noise. If capacity is high
relative to the *diversity* of examples, the model has enough freedom to fit
the noise too — and fitting noise looks identical to fitting signal from
*inside* the training set. You can't tell overfitting apart from real
learning by looking at training performance alone. You can only catch it by
testing on data the model never saw, which is why ML practice always holds
out a validation/test set that the model is forbidden to train on.

This is not a quirk of neural networks — it's a general property of any
learning system with finite examples and enough flexibility to memorize
them, which includes you. Cramming for an exam by memorizing the specific
practice problems is overfitting: perfect score on problems you've seen,
collapse on a problem that tests the same concept in an unfamiliar shape.
Drilling exclusively against one sparring partner, one bot AI, or one
opponent's replay pack is overfitting: your "model" of how to win has
learned that specific opponent's tendencies, not the general skill of
reading and adapting to *any* opponent.

The fix in ML translates directly to a fix for humans:
- **Regularization** (penalize unnecessary complexity) → keep your mental
  model simple enough that it's forced to capture the real pattern, not
  every exception.
- **More diverse training data** → practice against varied conditions,
  opponents, and problem framings, not one repeated setup.
- **A held-out test set** → deliberately test yourself on something you have
  never seen or practiced, and treat *that* score — not your familiar-drill
  score — as the true measure of whether you've actually learned.

## Real-world example

The canonical ML cautionary tale: a hospital trained a model to detect
COVID-19 from chest X-rays and got near-perfect accuracy in testing. It
later turned out the model had partly learned to recognize which hospital
ward — and therefore which X-ray machine and image watermark — a scan came
from, because sicker patients were scanned on different, older machines.
The model had "overfit" to a shortcut correlated with the label instead of
learning the actual disease markers. Deployed on new machines or new
hospitals, accuracy collapsed. This class of failure is well documented and
now has a name in the ML literature: shortcut learning.

The esports version: a player who grinds hundreds of games exclusively in
one specific matchup or against one training partner becomes devastating in
that narrow context and strangely fragile the moment the matchup changes.
They optimized for a distribution of one opponent, not the general skill
of reading information and adapting — the esports equivalent of a model
that memorized the watermark instead of the disease.

The hiring version: candidates who drill 500 memorized interview problems
can "pass" technical interviews built from a known problem bank, then
struggle the moment they face a genuinely novel problem in the room — they
overfit to the interview-prep dataset, not to problem-solving itself.

## Today's exercise

Pick one skill you're currently building.

1. Honestly separate your recent practice into two buckets: reps on
   **familiar** material (problems, opponents, scenarios you've seen
   before) versus reps on **novel** material you've never encountered.
2. If the novel bucket is empty or small, that's the finding — you have no
   real evidence you've generalized, only evidence you've memorized.
3. Today, deliberately create one **held-out test**: a problem, sparring
   partner, or scenario you have specifically avoided practicing on.
4. Attempt it once, cold, and score yourself honestly.
5. Write one sentence naming the gap between your "training" performance
   and your "held-out" performance. A large gap is not failure — it's
   the most useful data point you'll get all week, because it tells you
   exactly what to fix next.
