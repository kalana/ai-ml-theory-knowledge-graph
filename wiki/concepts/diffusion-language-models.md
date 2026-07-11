---
type: concept
flagged-updated: true
tags: [generative-models, diffusion, discrete, language-models, modern, beyond-cs236]
created: 2026-07-11
updated: 2026-07-11
sources: []
---

# Diffusion Language Models (dLLMs)

> **Modern development — beyond the CS236 syllabus** (though CS236 Lecture 10 / [[sedd|SEDD]] is its direct academic ancestor). By 2025–26 this went from research curiosity to production: Inception Labs' **Mercury** (2025), Google's **Gemini Diffusion** (announced I/O 2025, ~1,479 tokens/sec — ~5× faster than comparable autoregressive models) and its open-weights sibling **DiffusionGemma** (2026), and the **LLaDA** series, which showed diffusion LLMs follow scaling laws similar to autoregressive ones.

Language models that generate text by **iterative unmasking** instead of left-to-right prediction. Start from a fully masked sequence, and over $T$ denoising steps fill in tokens *in parallel*, refining low-confidence choices — a crossword solved by penciling in guesses everywhere and firming them up, rather than writing strictly left to right.

## Why it works (the vault already has the maths)

Discrete data breaks vanilla diffusion — you can't add Gaussian noise to token IDs ([[discrete-generative-modeling]]). The fixes the vault covers carry over directly:

- the **[[concrete-score]]** replaces the gradient-based [[score-function]] with ratios $p(y)/p(x)$ over one-token edits;
- forward/reverse **continuous-time Markov chains** replace SDEs ([[discrete-diffusion-sampling]]) — "noising" = randomly masking/corrupting tokens, "denoising" = learned unmasking;
- the score-entropy ELBO gives a perplexity bound ([[discrete-diffusion-likelihood-bound]]).

[[sedd|SEDD]] proved the recipe could match GPT-2; the 2025–26 systems scaled it. The dominant 2026 training pattern is to *initialise from a pre-trained autoregressive model* and continue training with the diffusion (masked-denoising) objective — cheaper than training from scratch.

## Trade-off vs autoregression

- **For:** parallel token generation → much lower latency at small batch sizes; natural **infilling** (edit the middle of a document — awkward for left-to-right models); bidirectional context at every step ([[causal-masking|no causal mask]]).
- **Against:** [[autoregressive-models|autoregression]] still holds the quality crown at frontier scale and gives exact likelihoods; diffusion LLMs pay for parallelism with multiple full-sequence passes and only a likelihood *bound*.

One sentence: **the first serious challenger to autoregression on its home turf, trading exact left-to-right likelihood for parallel, editable, low-latency generation.**

Related: [[sedd]], [[discrete-diffusion-sampling]], [[concrete-score]], [[discrete-generative-modeling]], [[autoregressive-models]], [[generative-model-families-(synth)]].
