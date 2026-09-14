# The Bitter Lesson

**Category:** AI &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, AI researcher Rich Sutton wrote a short essay distilling 70 years of
AI research into one uncomfortable pattern: **every time researchers tried
to build in human knowledge to make a system smarter, they were eventually
beaten by a simpler system that just used more computation and let the
system learn on its own.** Not sometimes — every time, in every subfield
Sutton checked: chess, Go, speech recognition, computer vision.

The "bitter" part is that this keeps surprising people, because building in
human knowledge *feels* like progress. It's satisfying: you understand the
domain, you encode what you know as rules or features, and you get a quick
win. But that win has a ceiling — it's capped by how much you personally
understood about the domain. A method that instead searches and learns from
data has no such ceiling. It scales with compute, and compute keeps getting
cheaper. So the hand-crafted system wins early and loses late.

The first-principles reason: **your knowledge is a compression of a finite
amount of pattern-matching you did over your lifetime.** A learning system
given enough data and compute performs its own pattern-matching over a far
larger space than you ever could. Encoding your knowledge as fixed rules
freezes the system at *your* ceiling. Building infrastructure that lets it
search and learn removes the ceiling — at the cost of needing more data and
compute, and being less satisfying to build, because you don't get to feel
clever about the domain.

This isn't "hand-crafted knowledge is always wrong" — it's a claim about
what wins *as compute scales up*, which for the last 70 years has always
been "a lot, and getting cheaper." The lesson is about where to invest your
engineering effort, not that understanding your domain is worthless.

## Real-world example

**Chess:** Deep Blue (1997) beat Kasparov using massive hand-tuned search
plus chess-specific heuristics that grandmasters helped design — knowledge
about piece value, king safety, pawn structure, baked in by humans. It
worked, but it was a ceiling: improving it meant humans finding more chess
knowledge to encode. Two decades later, AlphaZero learned chess from
self-play with almost no human chess knowledge beyond the rules, and
outclassed every hand-tuned engine, including Deep Blue's descendants — it
discovered its own evaluation of positions instead of using humans' encoded
one.

**Speech recognition:** for decades, systems were built from hand-designed
phoneme rules and human linguistic knowledge. They were replaced by systems
that just fed raw audio into large statistical/neural models with far less
built-in linguistic structure — and those systems won, once enough compute
and data existed to make the search worthwhile.

**Right now, in the exact domain you're using to read this:** the current
LLM agent ecosystem is having the same argument. Hand-crafted prompt rules,
rigid tool-call decision trees, and manually chosen few-shot examples are
the "Deep Blue" move — they work today and feel like real engineering. The
"AlphaZero" move is building infrastructure (better training data, better
feedback loops, better search/tool-use scaffolding the model can leverage on
its own) that lets the model itself get better at the task, rather than you
hand-encoding the solution. Sutton's lesson predicts which one wins as
models keep scaling.

## Today's exercise

Pick one system you're building or maintaining right now — a piece of
software, an agent prompt, a coaching program, even a personal workflow.

1. Find one place where you've hand-encoded *your own* judgment as a fixed
   rule, heuristic, or if/else branch (a prompt instruction, a scoring
   formula, a decision tree, a manually tuned threshold).
2. Ask: is this rule capturing something genuinely irreducible (a hard
   constraint, a safety boundary) — or is it a compressed guess at a
   pattern that more data/search/feedback could learn better than you can
   specify by hand?
3. If it's the latter, sketch — you don't have to build it today — what the
   "let it learn" version would look like: what data or feedback signal
   would let the system discover this rule itself instead of being told it.
4. Write one sentence on whether you'd actually make that trade today, and
   why (often the honest answer is "not yet — I don't have the data/compute
   budget," and that's a fine answer, as long as it's a deliberate one and
   not just default).
