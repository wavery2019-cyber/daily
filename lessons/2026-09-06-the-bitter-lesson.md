# The Bitter Lesson

**Category:** AI &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~7 min

## The idea

In 2019, researcher Rich Sutton wrote a short essay distilling 70 years of
AI history into one uncomfortable observation: **general methods that
scale with more computation consistently beat hand-crafted, human-knowledge-
based methods** — and researchers keep re-learning this the hard way,
because building in clever domain knowledge feels like progress in the
short term, right up until a bigger, dumber, more general method blows past
it.

The first-principles reason this happens: human-crafted knowledge is a
*fixed* asset. You encode what you currently understand about a problem —
your best heuristics, your best features, your best rules — and that
asset stops improving the moment you stop hand-editing it. A general
method (search, learning from data) is a *scaling* asset: it automatically
gets better as you feed it more compute or more data, with no additional
human insight required. Over a long enough timeline, the scaling asset's
slope beats the fixed asset's head start, every time. The lesson is
"bitter" because the researchers who invested years hand-engineering the
clever solution are, correctly, the ones most invested in it being right —
and it's usually them the general method displaces.

This isn't an argument for doing nothing clever. It's a sharper claim:
put your cleverness into the *search or learning process itself* (better
architectures, better optimizers, better data pipelines), not into
hand-coded domain knowledge that substitutes for search or learning. The
former compounds as compute grows; the latter is a ceiling.

## Real-world example

Chess is the cleanest case study. Deep Blue (1997) beat Kasparov using
handcrafted evaluation functions — chess grandmasters and programmers
encoded specific positional knowledge (piece values, king safety heuristics,
opening books) directly into the engine. It worked, but it was a ceiling:
improving it required more human chess expertise, which is a scarce,
slow-to-produce resource.

AlphaZero (2017) discarded almost all of that. It was given the rules of
chess and nothing else — no opening books, no handcrafted evaluation, no
grandmaster heuristics — and learned purely through self-play search plus
a general learning algorithm. Within 24 hours of self-play (a tiny amount
of compute by today's standards) it exceeded every handcrafted chess
engine that had taken decades of cumulative human chess knowledge to build.
The general method didn't just match the specialized one — it made the
specialized approach look quaint.

The same pattern shows up constantly in software you might build day to
day: a spam filter built from 200 hand-tuned regex rules will beat a naive
classifier for a while, then get permanently outclassed by a model trained
on a large labeled dataset — because the regex list stops improving the
day you stop personally adding to it, while the trained model improves
every time you add more data. Same story with translation (hand-built
grammar rules → statistical MT → neural MT), and with game AI more broadly
(scripted bot behavior → learned policies).

## Today's exercise

Look at something you're actively building or maintaining — code, a
coaching framework, a strategy playbook, anything with rules you've
accumulated over time.

1. Find **one hand-crafted rule or heuristic** in it — a special case you
   added because you personally noticed a pattern.
2. Ask: is this rule a *fixed asset* (it only gets better if I personally
   go add more rules) or could it be replaced by something that improves
   on its own as more examples/data/reps come in?
3. If it's fixed, don't necessarily rip it out today — but write one
   sentence naming what the "scaling" version of that fix would look like
   (more training examples, a search process, a feedback loop that
   self-corrects) so you know what you're trading off by keeping the
   shortcut.
