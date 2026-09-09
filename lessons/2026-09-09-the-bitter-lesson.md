# The Bitter Lesson

**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay that quietly became
one of the most-cited pieces of reasoning in modern AI. His claim: across
70 years of AI research, methods that leverage **computation** (search and
learning at scale) have consistently beaten methods that leverage **human
knowledge** (hand-crafted rules, features, and heuristics built from expert
understanding) — and the researchers who bet on human knowledge have,
again and again, learned this the hard way. Hence "bitter."

Here's the first-principles version of why this keeps happening.

When you build a system by encoding your own understanding into it — a
chess evaluation function that weights piece position the way a grandmaster
would explain it, a vision pipeline that detects edges the way you'd
describe an edge, a coaching playbook built from your own intuitions about
what works — you get something that works well **immediately**, because
it's front-loaded with real expertise. This is seductive. It's also a
ceiling: the system can never be smarter than the understanding you put
into it, because every judgment call was made by a human brain with limited
ability to see patterns in high-dimensional data.

Search and learning work differently. Instead of encoding *your* model of
the problem, you give the system a way to explore the space itself (search)
or extract patterns directly from data (learning), and you scale the amount
of computation thrown at that process. This starts out looking worse — a
system that has to discover everything from scratch is slow and dumb at
first. But it has no ceiling tied to any one person's insight. As compute
gets cheaper (Sutton notes this has held for 70 years and counting), the
learned/searched system keeps improving, while the hand-crafted system
stays exactly as good as the expert who built it, forever.

The trap is that hand-crafted systems win in the short run, which makes
them feel like the right investment — so people keep building them,
keep getting outcompeted a few years later by a general method plus more
compute, and keep being surprised.

## Real-world example

Computer chess is the cleanest case study. For decades, top engines (like
early Deep Blue) were built on hand-tuned evaluation functions: a team of
grandmasters and engineers assigned point values to piece positions,
king safety, pawn structure — literally encoding chess knowledge into
weights. It worked, and it beat humans in 1997.

Then AlphaZero (2017) threw almost all of that away. It was given only
the rules of chess and a search-plus-self-play loop, then let it run on
massive compute. No opening books, no hand-tuned heuristics. Within hours
of self-play it was beating the best hand-crafted engines in the world,
and its play looked alien to grandmasters — it found ideas no human had
encoded, because it wasn't limited to human ideas.

The exact same pattern shows up in esports AI: AlphaStar (StarCraft II)
and OpenAI Five (Dota 2) both beat systems and eventually top humans not by
encoding pro-level strategy by hand, but by running enormous numbers of
self-play games and letting strategy emerge from the search. And it shows
up outside AI, in your own domain as a coach or competitor: a scripted game
plan built entirely from what worked last season is a hand-crafted system —
it's excellent on day one and stale by the time opponents adapt, whereas a
team that builds a *fast feedback loop* (scrim data, VOD review, rapid
iteration) keeps improving past the ceiling of any one person's read on the
meta.

## Today's exercise

Find one place — in something you're building, coaching, or practicing —
where you've hand-encoded a rule of thumb instead of building a feedback
loop that could discover a better rule on its own.

1. Write down the heuristic in one sentence ("I always X when Y happens").
2. Ask: is this heuristic actually the ceiling of the system, or is there a
   way to let data/repetition/search find something better than my current
   best guess?
3. Pick the smallest possible test: for one decision today, don't apply the
   heuristic — instead gather the signal (data, feedback, an experiment)
   that would let you or the system *learn* the right call instead of
   assuming it.
4. Note whether the learned answer matched your heuristic. If it didn't,
   that gap is exactly where you were hitting a human-knowledge ceiling.
