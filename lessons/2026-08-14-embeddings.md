# Embeddings: How Machines Represent Meaning as Geometry
**Category:** AI / Technology &nbsp;|&nbsp; **Difficulty:** 2/5 &nbsp;|&nbsp; **Read time:** ~8 min

## The idea

Every modern AI system that "understands" language, images, or code is
secretly doing one thing: turning things into points in space, and treating
*distance* as *similarity*. That representation is called an **embedding**.

Here's the first-principles version. A neural network can't operate on the
word "dog" — it operates on numbers. So a language model learns to map every
word (or sentence, or image, or product, or user) to a long list of numbers
— a vector, typically a few hundred to a few thousand dimensions. This
mapping isn't arbitrary. It's trained so that things which are similar in
meaning end up as points that are close together in that high-dimensional
space, and things that are unrelated end up far apart.

Why does this work? Because during training, the model repeatedly predicts
words from context (or images from captions, or the next token from
everything before it). Two words that tend to appear in similar contexts
("king" and "queen," "dog" and "puppy") get nudged toward similar vectors
across millions of updates, purely because the optimization pressure is
"be useful for predicting context." Meaning falls out as a side effect of
compression — the model is forced to reuse the same directions in space for
concepts that behave the same way, because it doesn't have infinite
dimensions to give every word its own private, unrelated slot.

The famous illustration is vector arithmetic: `king − man + woman ≈ queen`.
That's not a party trick, it's evidence that the model has discovered a
consistent "gender" direction and a consistent "royalty" direction in the
space, independent of each other. Once meaning is geometry, you can *compute*
with it: similarity becomes "how close are two points" (cosine distance),
search becomes "find the nearest points to my query's point," and
clustering becomes "find groups of nearby points." This is the entire
mechanism behind semantic search, recommendation systems, RAG (retrieval-
augmented generation), and duplicate/plagiarism detection — none of them
need to understand language the way you do; they just need good coordinates.

## Real-world example

When you ask an AI coding assistant a question and it retrieves "relevant"
code from a large codebase it hasn't memorized, it isn't keyword-matching.
It embedded every function/file into vectors ahead of time, embedded your
question into the same space, and returned whichever code-vectors sit
closest to your question-vector. That's why it can find a function called
`compute_shipping_cost` when you ask about "how do we price deliveries" —
no shared keywords at all, but the *meanings* land near each other.

Spotify and Netflix recommendations work the same way: songs/shows get
embedded from listening/watching patterns, and "similar to what you like"
literally means "nearby points in taste-space." Fraud detection systems
embed transactions and flag ones that land in an isolated region far from
normal clusters. Even chess and Go engines build internal position
embeddings where "similar strategic situations" end up close together,
which is part of how they generalize to positions they've never seen
verbatim.

## Today's exercise

You don't need to write code to build intuition for this — you need to
predict geometry and check it.

1. Pick **five words or short phrases** from a domain you know well (e.g.,
   for esports: "aggro opener," "late-game scaling," "tilt," "vision
   control," "throw"). Before looking anything up, sketch on paper (or
   mentally rank) which pairs you'd expect to be *closest* in meaning and
   which would be *farthest*.
2. Go to a free embedding visualizer — the TensorFlow Embedding Projector
   (projector.tensorflow.org) lets you search a word and see its nearest
   neighbors in a real pretrained embedding space, no signup required. Or,
   if you have access to any AI chat tool, just ask it to rate the semantic
   similarity of each pair from 0-1 and compare to your predictions.
3. Note where your intuition and the model's geometry **disagreed**. That
   gap is often revealing: either you were using a connotation the training
   data doesn't share, or the model is only capturing shallow co-occurrence
   rather than the deeper relationship you had in mind.
4. Write one sentence on a practical use for this in something you're
   building or coaching: a search feature, a way to detect near-duplicate
   feedback, a way to group similar mistakes across game replays, etc.
