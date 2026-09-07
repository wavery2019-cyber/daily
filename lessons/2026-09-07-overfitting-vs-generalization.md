# Overfitting vs. Generalization
**Category:** AI / Technology (transfers to Learning, Coaching, Esports) &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

In machine learning, you split your data into a **training set** (what the
model learns from) and a **test set** (data it never sees until you're
checking how good it actually is). You do this because a model can get
excellent at the training set in a way that has nothing to do with being
good at the task.

Here's the mechanism. A model is just a function with a huge number of
adjustable knobs, tuned to minimize error on the examples in front of it.
If it has enough knobs and you let it tune for long enough, it will find a
way to drive training error toward zero — including by memorizing quirks
specific to *those exact examples* that don't hold anywhere else: a
watermark that happened to appear on only the cat photos, a formatting
artifact that happened to appear on only the spam emails. The model isn't
learning "cat" or "spam" — it's learning a decision rule that happens to
score perfectly on the pile of examples you gave it. That's **overfitting**:
performance on the training data goes up while performance on new,
unseen data goes down, because the model spent its capacity fitting noise
instead of signal.

The fix in ML is structural, not just "try harder": hold out data the
model never trains on, and use *that* — not training performance — as the
only honest measure of whether learning generalized.

The first-principles version of this, stripped of the ML vocabulary,
applies to any learner: **anything that adapts to minimize error on a
narrow, fixed set of examples will start exploiting quirks of that set
instead of learning the general skill, once the easy signal runs out.**
This is true of neural networks, and it's true of you. The tell is
identical in both cases: performance on the thing you've been training on
keeps climbing, but performance on anything slightly different stalls or
drops. That gap *is* the overfitting — not a separate problem, its
direct symptom.

## Real-world example

The canonical ML illustration (from a 2016 paper on model interpretability)
is a classifier trained to tell huskies from wolves that hit high
accuracy — and turned out to have learned almost nothing about the animals.
It had learned "snow in the background = wolf," because in the training
photos, wolves happened to be shot in snowy settings and huskies weren't.
Swap in a husky standing in snow, and the model confidently calls it a
wolf. Perfect training performance, zero generalization, because the
model fit a correlation that was real *in that dataset* and meaningless
outside it.

The esports version: a player who grinds exclusively in scrims against the
same one or two training partners can look unbeatable in-house while
being mediocre in open bracket play. They haven't learned the matchup in
general — they've learned that specific opponent's habits, tells, and
mistakes. The gap only shows up the moment the "test set" (a new,
unfamiliar opponent) arrives. The same thing happens at the team level: a
squad that over-tunes its draft strategy to one scrim partner's tendencies
can look dominant in practice and then fall apart in a tournament against
styles it never trained against.

The programming version: writing code until it passes the exact test
cases given, rather than until it correctly implements the spec. It's easy
to special-case your way to green tests while leaving the actual logic
wrong for any input the test suite didn't happen to cover — which is why
"all tests pass" and "the code is correct" are not the same claim, and why
a code reviewer trying inputs you didn't test is playing the role of the
held-out set.

## Today's exercise

Pick one thing you're currently training — a game matchup, a codebase, a
technique you're coaching someone on, a subject you're studying.

1. Name the **exact "training set"** you've been practicing against: the
   specific opponents, problems, test cases, or scenarios you keep
   returning to.
2. Ask directly: has your performance on *that specific set* improved
   faster than your performance on anything slightly different? If you
   don't know, that's the finding — you've been optimizing blind.
3. Construct one **held-out test** today: an opponent you haven't played,
   a problem shaped differently than your usual drills, a question from
   someone who doesn't already know your material. Something your recent
   practice could not have specifically prepared you for.
4. Run it, and write one sentence on whether the skill transferred or the
   gap showed up. Either answer is useful — a transfer gap found today is
   a training plan for tomorrow.
