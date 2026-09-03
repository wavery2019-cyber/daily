# The Bitter Lesson
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay distilling 70 years of
AI research into one uncomfortable pattern, which he called "The Bitter
Lesson": **general methods that leverage more computation eventually beat
methods that leverage human-crafted domain knowledge — every time, and by a
lot.**

Here's the first-principles version. There are only two kinds of techniques
that scale automatically as computation gets cheaper: **search** (trying
many possibilities and keeping what works) and **learning** (extracting
patterns from data). Everything else — expert rules, hand-tuned features,
heuristics an expert believes capture "how the problem really works" — is
capped by the depth of human insight that produced it. That insight doesn't
grow when you throw a bigger computer at it. But search and learning do:
give them 10x the compute or data, and they get better, automatically, with
no additional human cleverness required.

So there are two lines on a graph. The hand-engineered line starts higher
(a human's domain knowledge gives an early boost) but is nearly flat — it's
bounded by what people already understood when they built it. The general
method's line starts lower and embarrassingly dumb, but its slope tracks
compute, which has grown exponentially for decades. The lines cross. After
the crossing, the "smarter," more human-designed system doesn't just lose —
it becomes dead weight, because the assumptions baked into it turn out to
mismatch how the problem is actually structured at scale, and now they're
constraining a system that would otherwise have found a better structure on
its own.

The "bitter" part: researchers repeatedly built elegant systems encoding
real expertise, watched them win in the short term, and then watched a
cruder search- or learning-based competitor blow past them a few years
later once compute caught up. It stings because the expert knowledge felt
like the *point* — and computation made it a detour.

## Real-world example

**Chess.** Early chess programs tried to encode grandmaster concepts —
piece value tables, positional heuristics, opening theory. Deep Blue beat
Kasparov in 1997 mostly through brute-force search over a hand-tuned
evaluation function — already leaning general. Two decades later,
AlphaZero discarded the hand-tuned evaluation entirely: it learned its own
evaluation function purely from self-play, with search on top, and crushed
the best hand-engineered engine of its time within hours of training.

**Language.** For decades, NLP was built from linguistic knowledge: hand-
written grammars, part-of-speech taggers, parse trees, curated feature
sets. Statistical methods with more data quietly outperformed them.
Modern LLMs took the general method to its extreme — no hand-built grammar
at all, just a simple learning objective (predict the next token) applied
to enormous data and compute — and now write more fluent, flexible
language than any rule-based system ever did.

**Esports/coaching version.** A coach who scripts fixed answers for every
opponent scenario ("if they open X, do Y") is doing the hand-engineered
thing: it works great against opponents that behave the way the script
predicted, and falls apart the moment someone does something the coach
didn't anticipate — because the script's ceiling is the coach's own
foresight. A player who instead drills fast, accurate read-and-react
against varied, high-volume reps builds a *general* skill that keeps
improving with more practice reps, and generalizes to matchups nobody
scripted for. The script wins early; the trained instinct wins as the
practice volume scales up.

## Today's exercise

Find one piece of hand-engineered logic in something you're building or
teaching right now — a fixed rule, a hardcoded heuristic, a memorized
script — and stress-test it against the Bitter Lesson:

1. Name the rule (e.g., "I always do X when Y happens" — in code, in a
   coaching plan, in a decision process).
2. Ask: is this rule encoding *my* current understanding of the problem,
   or a property of the problem itself? If someone gave you 10x more
   data, reps, or compute, would this rule still be the right one — or
   would it start actively getting in the way?
3. If it's likely to get in the way, sketch (don't necessarily build yet)
   what the general-method version would look like: what data or feedback
   loop would let the "right rule" be learned or discovered instead of
   asserted.
4. Write one sentence on whether you should keep the hand-engineered rule
   for now (the crossing point hasn't arrived yet) or start building the
   general replacement today.

The goal isn't to distrust all expertise — early on, the hand-engineered
line is genuinely higher. The goal is noticing *which side of the crossing
point* you're on before you over-invest in a ceiling.
