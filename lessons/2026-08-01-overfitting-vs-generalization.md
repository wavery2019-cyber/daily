# Overfitting vs. Generalization
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

Every learning system — a neural network, a person, a team's game plan —
has two separate jobs that feel like one job: do well on the examples you've
already seen, and do well on examples you haven't seen yet. Only the second
one actually matters, but the only thing you can directly optimize is the
first.

**Overfitting** is what happens when a system gets very good at the first
job in a way that doesn't transfer to the second. From first principles: any
optimizer with enough capacity, given a fixed, finite set of training
examples, can always reduce its error on those specific examples further by
memorizing their quirks — including the noise, coincidences, and irrelevant
detail that happen to be in that sample but aren't part of the real
underlying pattern. Once it starts fitting noise instead of signal, it gets
*worse* at everything it hasn't seen, even while it looks like it's
improving (training error keeps dropping).

**Generalization** is performance on the unseen case — the real target.
The classic diagnostic is a gap: if performance on "stuff you trained on"
keeps climbing while performance on "stuff you didn't train on" stalls or
falls, you're not learning the pattern anymore, you're memorizing the
sample. This is why ML practitioners hold out a validation set they never
train on — it's the only honest measurement of whether learning is actually
happening.

The mechanism generalizes past ML: it applies anywhere an optimizer (a
gradient step, a rep, a game plan) is scored against a *fixed, limited*
slice of reality. Small or narrow training data → more room to memorize
noise → bigger gap. Diverse training data closer to the real distribution
you'll be tested on → less room for noise to look like signal → smaller
gap.

## Real-world example

**In ML:** a model trained on 500 photos of dogs taken by one photographer
in one location can hit 99% accuracy on those photos by learning "dogs
appear against this specific background" instead of "what a dog looks
like." Test it on new photos from a different setting and accuracy craters
— it memorized the training set's incidental noise, not the concept.

**In esports:** a player who drills exclusively against one friend's
specific habits (always dodges left, always opens with the same combo)
gets extremely good at punishing *that exact pattern* — and then loses to
a tournament opponent with a slightly different tendency, because what they
learned was "beat this one person's noise," not "read and react to
approach patterns in general." Same failure mode as the dog-photo model.

**In coaching / life:** a student who preps for an exam by memorizing the
prior year's specific questions can ace a practice test built from that
same bank and then do poorly on the real exam, which tests the same
concepts with different surface details. High "training set" score, low
generalization — the gap is the tell.

This connects directly to yesterday's lesson on deliberate practice: a
narrow drill with fast feedback is exactly right for building a skill — but
if you *never vary the scenario*, you're training on a training set of one,
and you will overfit to it. The fix isn't less feedback, it's more diverse
conditions to test the pattern against.

## Today's exercise

Give one skill you're training a mini train/validation split, today:

1. Pick the skill and the specific thing you've been drilling (a matchup,
   a coding pattern, a exam topic, a technique).
2. Define a **held-out test**: a version of the challenge you have
   deliberately *not* practiced on — a different opponent, a slightly
   different problem, a new data point — but that's testing the same
   underlying concept.
3. Run yourself against it once, cold, and score it honestly.
4. Compare that score to your performance on the exact scenarios you've
   been drilling. A big gap means you've been memorizing, not learning —
   and tomorrow's practice should trade some repetition for variety.
