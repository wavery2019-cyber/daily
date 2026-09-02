# The Bitter Lesson

**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay distilling 70 years of
AI research history into one uncomfortable observation: **general methods
that leverage more computation almost always beat methods that leverage
human-crafted domain knowledge — and the gap grows as compute gets
cheaper.** He called it "the bitter lesson" because researchers keep
learning it the hard way, generation after generation, and it stings each
time.

The first-principles reason this holds: human knowledge is a **compressed,
lossy summary** of patterns we noticed in a domain. It's useful when data
and compute are scarce, because it gives a system a head start. But that
head start is also a ceiling — you can't hand-code more nuance than you
personally understood well enough to write down. A method that instead
*searches* or *learns* directly from raw data and experience isn't capped
by what any one person understood. As compute grows, the learning method
eventually blows past the hand-engineered one, because it can discover
patterns no human ever noticed or could articulate.

This isn't an argument that expertise is worthless — it's an argument about
**where to spend your engineering effort**. The losing move, over and over
in AI history, has been building elaborate systems that encode *how we
think the problem should be solved*. The winning move has been building
simple, general systems that can *search and learn at scale*, and getting
out of their way.

## Real-world example

Chess and Go are the cleanest illustrations. Early chess engines were huge
edifices of hand-coded heuristics — piece values, positional rules,
opening books written by grandmasters. They worked, until brute-force
search with more compute (Deep Blue) started beating them, and later,
learned evaluation functions (AlphaZero) beat *those* by training purely
from self-play, discarding essentially all human chess knowledge as a
starting point. AlphaZero didn't know chess theory was "correct" — it
rediscovered better ideas than the theory contained.

The same story played out in NLP. For decades, machine translation and
speech systems were built from hand-crafted grammars, parts-of-speech
taggers, and linguistic rules written by experts. They were slow to
improve and brittle outside their designed cases. Statistical and later
neural methods that just learned patterns from massive text corpora, with
almost no linguistic engineering, eventually outperformed every rule-based
system — which is exactly why the LLM you're reading this from is a
general next-token predictor trained on data, not a system full of
hand-written grammar rules.

The practical version for anyone building AI products today: teams that
spend months hand-engineering prompt logic, retrieval heuristics, or
rigid decision trees to patch a model's weaknesses often get outpaced by
teams that instead improve the data, scale the context, or wait one model
generation — because the underlying capability curve is moving faster than
the hand-engineered patch can keep up with it.

## Today's exercise

Look at one system you're currently building or maintaining — a prompt
pipeline, a coaching framework, a game strategy, a piece of software.

1. Find **one place where you've hand-coded a rule or heuristic** to handle
   a specific case (an if/else branch, a fixed threshold, a scripted
   response, a memorized opening line).
2. Ask: *is this rule encoding something a more general method — more
   data, more search, more training, more repetitions — could learn or
   discover on its own, probably better?*
3. If yes, don't necessarily rip it out today — but write one sentence on
   what the general alternative would look like, and what it would cost
   to try (more compute, more data collection, more training time).
4. If you conclude the hand-coded rule is genuinely the right call (data
   is too scarce, the domain is too narrow, latency matters more than
   marginal gains), write down *why* — that's the exception case Sutton's
   essay says to watch for, not the default to reach for.

The goal isn't to distrust expertise — it's to notice, once a day, when
you're spending effort encoding knowledge versus spending effort building
something that can acquire knowledge on its own.
