# The Bitter Lesson

**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay distilling 70 years of
AI history into one uncomfortable pattern, since nicknamed "the bitter
lesson": **general methods that scale with computation consistently beat
methods that encode human expert knowledge — and the win grows over time.**

There are two ways to build a system that solves a hard problem:

1. **Bake in human knowledge.** Hire experts, extract their heuristics, hand
   craft rules, features, or search shortcuts based on how *we* think about
   the problem (e.g. "in chess, control the center" or "in speech, phonemes
   follow these grammar rules").
2. **Build a general method and feed it computation.** Give a system search
   and learning — the two techniques that scale arbitrarily with more compute
   and data — and let it discover its own patterns, with minimal
   problem-specific scaffolding from us.

Approach 1 wins early. It's faster to build, it produces results sooner, and
it *feels* smarter because you can see your own expertise inside the system.
Approach 2 usually starts out looking worse — clumsy, slow, unimpressive.

But approach 1 has a hidden ceiling: it can never exceed the knowledge you
put into it, and every hand-crafted rule is also an assumption the system
now *can't* question. Approach 2 has no such ceiling — as compute and data
grow, it keeps improving, and it routinely finds strategies the human
experts never considered, because it isn't constrained by our priors.

The first-principles reason this holds: human intuition about a domain is
itself a compressed, lossy summary — it drops information because our
working memory and attention are small. A system built from that summary
inherits the compression loss. A system that instead searches/learns
directly from raw data or self-play access information density we can't
manually encode — and that gap only widens as more compute becomes
available to exploit it.

## Real-world example

Chess is the cleanest case. For decades, engines like Deep Blue won by
combining brute-force search with evaluation functions hand-tuned by
grandmasters — control the center, weight piece values a certain way,
penalize doubled pawns. It worked, and it felt like distilled chess wisdom.

Then in 2017, DeepMind's AlphaZero was given almost none of that. Just the
rules of chess, self-play, and a general search-plus-learning loop — pure
computation applied to the problem, no grandmaster heuristics. Within
**four hours** of self-training it surpassed Stockfish, the best
hand-engineered engine in the world, and it played moves grandmasters
initially thought were mistakes — sacrifices and pawn structures that
violated "known" chess principles but were simply better.

The same pattern shows up outside AI. In basketball, decades of coaching
doctrine treated the mid-range jumper as a "fundamental" shot. Once teams
started running the numbers instead of trusting inherited wisdom, the data
said something the doctrine never would have: three-pointers and layups
were worth more expected points per possession than mid-range shots — full
stop. The teams that let data override the received heuristic (starting
with Daryl Morey's Rockets) reshaped how the entire league plays. The
heuristic wasn't stupid — it was just a compressed approximation that
computation-backed evidence eventually beat.

## Today's exercise

Pick one place where you're currently following a hand-me-down rule or
heuristic instead of testing it directly — a "best practice" in your code,
a strategic convention in a game you play, a rule of thumb in how you coach
or study.

1. **Name the heuristic explicitly.** Write the actual rule you're following
   and where you got it (a mentor, a guide, "everyone does it this way").
2. **Design one cheap way to let evidence override it** — an A/B of two code
   approaches with a benchmark, two game strategies tracked over 10 games,
   a technique tried against its "textbook" alternative.
3. **Run it once today**, and write one sentence on whether the data agreed
   with the inherited rule or contradicted it.

Either outcome is useful: if the heuristic held up, you now have evidence
instead of folklore; if it didn't, you just found an edge everyone else is
leaving on the table because they never checked.
