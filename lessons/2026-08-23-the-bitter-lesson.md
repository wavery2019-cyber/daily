# The Bitter Lesson
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay that's become one of
the most-cited pieces of thinking in the field, precisely because it keeps
being re-learned the hard way. He called it "The Bitter Lesson," and its
claim is uncomfortable for anyone who takes pride in domain expertise:

> Methods that leverage **computation** eventually and decisively beat
> methods that leverage **human knowledge** — every time, in every subfield
> of AI, for seventy years running.

Here's the first-principles version of why. When you build a system to
solve a problem, you have two levers:

1. **Encode what you know.** Hand-craft rules, features, heuristics — pour
   your expertise directly into the system. This works immediately and
   feels like progress, because you can see your own understanding
   reflected in the machine.
2. **Build a general method that searches or learns**, and let it consume
   more computation and data over time.

Lever 1 is bounded by *your* current understanding — it cannot exceed what
you already know how to articulate. Lever 2 is bounded only by how much
compute and data you can throw at it, and compute has been growing
exponentially for decades while human insight grows linearly at best. Any
time these two levers compete, it's a matter of *when*, not *if*, lever 2
wins — and the crossover tends to arrive faster than the experts embedded
in lever 1 expect, which is what makes the lesson "bitter": it keeps
catching smart, credentialed people off guard.

This isn't an argument that expertise is worthless — it's an argument about
where to invest it. The highest-leverage move is usually to build the
*scaffolding that lets a general method learn*, rather than to hand-encode
your current best answer directly into the system.

## Real-world example

**Chess.** Early chess programs were stuffed with grandmaster-derived
heuristics — piece-square tables, opening books, hand-tuned evaluation
rules. Deep Blue beat Kasparov in 1997 largely through brute-force search
plus some of that hand-tuned knowledge. Two decades later, AlphaZero was
given almost none of that — just the rules of the game — and taught itself
through self-play, discovering openings and strategic principles humans
had spent centuries codifying, in a matter of hours. It didn't just match
the hand-engineered systems; it made their accumulated chess knowledge look
narrow by comparison.

**Language.** For decades, NLP was built from hand-crafted grammars,
part-of-speech taggers, and feature engineering that linguists and
engineers argued over for years. Transformers plus scale (more data, more
parameters, more compute, minimal task-specific engineering) blew past all
of it. The "insight" wasn't a cleverer grammar — it was removing
constraints so the general method could scale.

**Coaching (the same pattern, smaller scale).** A coach who hands a team a
rigid, hand-designed playbook — "this is the correct build order," "this is
the correct rotation" — is playing lever 1. A coach who instead builds the
*system* for fast iteration — scrim reps, immediate VOD review, a feedback
loop players run themselves — is playing lever 2. The rigid playbook is
only ever as good as the coach's current knowledge; the feedback system
keeps improving as the team accumulates more reps than the coach could ever
hand-analyze alone.

## Today's exercise

Look at one system, project, or process you're actively building or
running — a codebase, a training plan, a workflow, a strategy doc.

1. Find **one place where you've hand-encoded your current best answer** as
   a fixed rule, heuristic, or fixed set of instructions.
2. Ask: is this rule standing in for something that could instead be a
   *learnable or adaptive* component — one that improves with more
   data/reps/feedback instead of staying frozen at what you knew when you
   wrote it?
3. Write one or two sentences describing what the "lever 2" version would
   look like, even if it's more expensive to build today than the rule was.
4. If it's cheap enough, make one small step toward it today — e.g. replace
   a hardcoded threshold with something measured, or turn a fixed
   instruction into a checklist that gets updated after every real
   feedback cycle.

You don't have to rebuild the whole system. The point is training yourself
to notice, in real time, when you've reached for lever 1 out of habit when
lever 2 was available.
