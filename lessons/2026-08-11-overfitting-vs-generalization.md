# Overfitting vs. Generalization
**Category:** AI / Learning &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In machine learning, a model is trained by showing it examples and adjusting
it to make fewer mistakes on them. There are two very different ways it can
get good at that:

- **Generalization**: it learns the actual underlying pattern that produces
  the examples, so it performs well on new examples it has never seen.
- **Overfitting**: it learns the *specific* examples — including their
  noise, quirks, and coincidences — well enough to ace them, but that
  learning doesn't transfer to anything new.

The tell for overfitting is a gap: near-perfect performance on what you
trained on, mediocre-or-worse performance on anything slightly different.
The model (or person) hasn't found the rule — it's found a lookup table
disguised as a rule.

This happens because training signal is ambiguous. Any finite set of
examples is consistent with many possible underlying patterns, including
some that are just "memorize these exact cases." Without something pushing
the learner toward the *simpler, more general* pattern, it has no reason to
prefer the rule over the lookup table — the lookup table scores just as
well on everything it's been shown. In ML this is fought with techniques
like regularization (penalizing needless complexity) and held-out test
sets (checking performance on data the model never trained on, so
memorization can't hide).

The same failure mode shows up constantly in human skill-building, and it's
the natural follow-on risk from yesterday's lesson on deliberate practice:
if you drill one narrow scenario over and over with the *same* setup, you
risk building a lookup table for that exact scenario instead of the
underlying skill. You get great at the drill and no better at the game.

## Real-world example

**AI**: A model trained to detect pneumonia in chest X-rays performed
excellently in testing — then it came out the model had partly learned to
recognize the specific hospital's scanner markings and image formatting
that correlated with sicker patients in the training hospitals, not the
actual lung pathology. Swap in X-rays from a different hospital and
accuracy collapsed. It had overfit to spurious correlations that were
real in the training data but not causal.

**Esports**: A player memorizes the exact build order and timing to beat
one specific opponent's replay, or drills a combo only against a training
dummy standing still in one position. It looks like mastery — flawless
execution in that exact context. Then a live opponent changes tempo,
positioning, or a single variable, and the "mastery" evaporates, because
what was learned was the fixed sequence, not the underlying read-and-react
skill that produces the sequence.

**Coaching / studying**: Someone preparing for an exam by memorizing the
exact practice questions and answers gets 100% on that practice set and
then struggles on the real exam, where the questions test the same
concept from a different angle. High score on the practice set, low
transfer — the classic overfitting signature.

## Today's exercise

Before you practice anything today, define your own "held-out test set" —
a variant of the skill you're *not* going to practice on, that you'll try
only once, at the end, to check for real transfer:

1. Pick the skill or drill you're working on today.
2. Before drilling, write down one deliberately different condition you
   will **not** practice under (a new opponent pattern, a harder problem
   variant, a scenario with one changed variable).
3. Do your normal focused practice on the main version.
4. At the end, attempt the held-out variant *once*, cold, and be honest
   about the result.

A big drop-off from your drilled performance to your held-out performance
means you've been building a lookup table, not the skill — and now you
know to vary your practice conditions instead of repeating the exact same
setup next time.
