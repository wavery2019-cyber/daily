# Interleaving
**Category:** Psychology / Coaching &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

Last lesson covered deliberate practice: isolate a weakness, drill it with
fast feedback. The obvious next question is *how to arrange multiple things
you're drilling* — and here most people's instinct is wrong.

The instinct is **blocking**: practice skill A twenty times in a row, then
skill B twenty times, then skill C. It feels efficient, and it produces the
best performance *during the practice session itself*. But decades of
learning-science research (Rohrer, Bjork, and others, going back to a
classic 1978 study by Shea & Morris) show that blocked practice produces
worse long-term retention and worse transfer than **interleaving** — mixing
A, B, and C together in an unpredictable order within the same session.

The first-principles reason is uncomfortable but important: **the thing
that makes interleaving harder in the moment is the same thing that makes
it work.** When you block practice, your brain can "coast" — it keeps the
same mental setup loaded and doesn't have to re-identify which skill is
needed. Fluency during the block is partly an illusion of that coasting,
not evidence of learned skill. When you interleave, every single rep forces
two operations blocked practice lets you skip: (1) *discriminating* which
skill/pattern applies here, and (2) *retrieving* the right response from
memory rather than just continuing an already-loaded one. Both of those are
exactly the operations you need at the moment of real-world use, when
nobody tells you in advance which skill the situation calls for. You are
trading a smoother practice session for a harder-won, more durable, more
transferable memory trace — a classic case of a "desirable difficulty."

This connects directly to AI: it's the same reason curriculum learning and
naive "train on task A fully, then task B" sequencing causes catastrophic
forgetting in neural networks, while shuffled, interleaved training data
produces representations that generalize better across tasks. Same
underlying mechanism — a system (biological or artificial) that never has
to discriminate between contexts doesn't build a representation that
distinguishes them.

## Real-world example

**Math education**: Rohrer & Taylor (2007) had students practice four types
of geometry problems. One group did blocked practice (all of type A, then
all of B, etc.); the other did the identical problems in interleaved order.
On a test the next day, blocked-practice students scored *better* — the
coasting illusion. On a test a week later, interleaved students scored more
than double the blocked group. The blocked group's fluency had evaporated;
it was never real retention, just short-term momentum.

**Esports**: A player grinding "aim training" who does 200 reps of tracking
targets, then 200 reps of flicking to static targets, then 200 reps of
clearing angles, is blocking. They'll feel great by rep 150 of each block.
A player who randomizes which of those three drills fires each round is
interleaving — every rep, their brain has to first recognize *which*
skill this is before executing it, which is precisely the recognition step
that has to happen mid-game when the situation isn't labeled for you.

**Coding**: Doing ten LeetCode problems in a row from the same tagged
category ("today: dynamic programming") is blocking — by problem 5 you're
pattern-matching to "DP" before you've even read the problem. Doing a mixed
set where you don't know if the next problem needs DP, a graph traversal,
or a two-pointer trick forces the harder, more transferable skill:
*recognizing* which category a novel problem belongs to, which is the part
that actually fails you in unfamiliar real-world code or an interview.

## Today's exercise

Take whatever you're deliberately practicing and interleave it:

1. Pick **two or three sub-skills** you'd normally drill separately (three
   chess tactics themes, three coding problem types, three mechanical
   esports drills, three coaching scenarios).
2. Put reps of each into one shuffled sequence — genuinely random order,
   not "ABCABC" (which you can still predict). A deck of cards or a random
   number generator works.
3. Do 15-20 reps total, switching skill every single rep according to the
   shuffled order.
4. Notice that it feels *worse* than blocked practice — slower, more
   effortful, more mistakes. That discomfort is the signal it's working,
   not a signal to switch back to blocking.

Bonus: if you tracked a blocked-practice session recently, compare how it
*felt* in the moment versus how much you could still do a week later. That
gap is the illusion interleaving exists to close.
