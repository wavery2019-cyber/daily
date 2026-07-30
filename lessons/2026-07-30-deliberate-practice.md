# Deliberate Practice
**Category:** Psychology / Coaching &nbsp;|&nbsp; **Difficulty:** 1/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

Most people conflate "practice" with "deliberate practice." They are not the
same thing, and the difference is why two people can log the same number of
hours at a skill and end up at wildly different levels.

**Practice** is just repetition: playing games, writing code, running drills.
It produces *some* improvement, but it plateaus fast, because your brain
only has to work hard when something is unfamiliar. Once an action becomes
comfortable, you stop generating new signal for improvement — you're just
reinforcing whatever pattern you already have, good or bad.

**Deliberate practice** (a term from psychologist Anders Ericsson's research
on expert performers) is a narrower, more demanding activity with four
specific ingredients:

1. **A specific target just past your current ability** — not "get better at
   chess," but "stop losing games where I misjudge rook endgames."
2. **Full concentration** — deliberate practice cannot be done on autopilot
   or while multitasking. That's part of why it's tiring in a way normal
   practice isn't.
3. **Immediate, accurate feedback** — you need to know within seconds or
   minutes whether the last rep was right or wrong, not find out days later.
4. **Repetition with adjustment** — you repeat the narrow thing, correct
   based on the feedback, and repeat again. The loop, not the single
   attempt, is the unit of improvement.

The first-principles reason this works: skill is built by your brain
refining internal models through error signal. No error signal (because the
task is too easy, or feedback is delayed/absent) means no refinement — you
get volume without gradient. This is the same reason a neural network stops
learning once its loss stops producing useful gradients: repetition alone
is not the mechanism, *corrective signal* is.

## Real-world example

Ericsson's original studies were on violinists at a Berlin music academy.
The top-tier performers didn't differ from the merely-good ones in raw hours
played — they differed in hours of *solitary, focused, feedback-driven
drilling* on the specific passages they couldn't yet play, versus hours
spent just playing pieces they already knew.

The esports version of this is the difference between "queueing ranked" and
"training." Queuing ranked games is closer to practice — it's fun, it's
repetition, but a huge fraction of each game is spent on situations you
already handle fine, and feedback (a loss) arrives 20-40 minutes after the
mistake that caused it, diluted among a hundred other events. Pro players
who improve fastest instead isolate one weakness (say, a specific mechanical
combo, or reads on one matchup), drill it in a custom lobby or against a
scripted scenario, and get feedback within seconds of each rep.

The same split shows up in programming: writing yet another CRUD app you
already know how to build is practice. Deliberately writing a small program
under a constraint you haven't mastered (no mutable state, a time budget, a
specific algorithm class) with a test suite giving instant pass/fail is
deliberate practice.

## Today's exercise

Pick one skill you're actively building (a game, a codebase, a coaching
technique, anything). Do this in the next sitting you spend on it:

1. Name **one specific, narrow weakness** — not "get better," but a single
   recurring mistake or gap.
2. Set up a way to get **feedback within seconds**, not after the fact
   (a test, a scripted drill, a mentor watching, a metric you can check
   immediately).
3. Drill **only that** for 20 focused minutes — no autopilot reps on things
   you already do well.
4. Write one sentence on what changed between rep 1 and rep 20.

If you can't find a way to get fast feedback on the weakness you picked,
that's useful information too — it means part of today's real task is
building the feedback loop itself, before you can practice deliberately.
