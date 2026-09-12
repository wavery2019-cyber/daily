# Embeddings: How Machines Represent Meaning as Geometry
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

Every modern AI system that "understands" text, images, code, or audio does
it the same way underneath: it turns the thing into a list of numbers — a
**vector** — called an **embedding**, and arranges those vectors in space so
that *similar things end up close together*. Search, recommendations,
retrieval-augmented generation (RAG), even the "find related issue" feature
in your bug tracker — all of it is nearest-neighbor lookup in some vector
space.

The first-principles part that makes this click: nobody hand-designs what
the dimensions of that space mean. A neural network is trained on a task —
predict the next word, predict whether two sentences appear in similar
contexts, predict a missing patch of an image — and to get better at that
task, it has to compress each input into a small set of numbers that
preserve the information relevant to the task. Because "meaning" is exactly
the information you need to predict context, the vectors that fall out of
this optimization end up organized by meaning, as a side effect, without
anyone specifying "dimension 47 = formality" or "dimension 112 = royalty."

Two things follow from that:

1. **Similarity becomes a geometry problem.** Once two things are vectors,
   "how similar are they" is just an angle (cosine similarity) or a
   distance between two points. This is why embedding-based search finds
   "cheap flight" when you type "budget airfare" — no shared words, but
   nearby vectors — where keyword search fails.
2. **Relationships become directions.** The classic demonstration:
   `vector("king") - vector("man") + vector("woman") ≈ vector("queen")`.
   The direction from "man" to "woman" encodes something like "gender,"
   consistently enough that adding it to an unrelated word nudges it the
   same way. Analogies, categories, and relationships are literally
   arithmetic in this space.

Real embeddings have hundreds or thousands of dimensions — far more than
humans can picture. Tools like t-SNE or PCA squash them down to 2D for
pretty visualizations, but that's a lossy projection for our benefit; the
model itself never "sees" a 2D picture, only the high-dimensional geometry.

## Real-world example

This is exactly how the coding assistant you're using right now finds
relevant context in a large codebase or document set: it doesn't grep for
your exact words, it embeds your query, embeds chunks of the codebase
ahead of time, and pulls whichever chunks are nearest in vector space —
that's what "RAG" (retrieval-augmented generation) means in practice. It's
why you can ask a vague question about "the auth thing" and still get the
right file back, even if that file never contains the word "auth."

Spotify and YouTube recommendations work the same way: songs and videos get
embedded based on who listened to what together, not by genre tags a human
assigned. Two songs end up close in the space because the *same people*
tend to play them back to back — the geometry captures a pattern no one
explicitly labeled. The same trick powers fraud detection (transactions
that embed near known fraud clusters), image search, and duplicate-bug
detection in issue trackers.

## Today's exercise

Build intuition for the geometry, then check it against a real model.

1. Pick 5 words or short phrases from a domain you know well (esports
   terms, programming concepts, whatever). Example set:
   `["jungle", "support", "carry", "cooldown", "vision"]`.
2. On paper, rank which **pairs** feel closest in meaning to you, and
   which feel most distant. Write down your top-1 closest pair and your
   most-distant pair, with one sentence on *why* — this forces you to
   notice what "similarity" even means to you (role vs. mechanic vs.
   game-phase).
3. If you have access to any embedding model (an API, a local
   `sentence-transformers` model, or an online embedding playground),
   embed the 5 terms and compute cosine similarity for every pair. See
   whether the model's closest/most-distant pair matches your guess.
4. Write one sentence on where your intuition and the model's geometry
   disagreed, and why you think that gap exists.

If you don't have a model handy, do step 2 anyway and then look at how your
coding assistant or search bar surfaces "related" results today — try a
query using different words than the target document uses, and see whether
it still finds it. That's the embedding space at work.
