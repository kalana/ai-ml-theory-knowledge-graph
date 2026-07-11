---
type: entity
flagged-updated: true
tags: [cs236, discrete-data, diffusion, language-models]
created: 2026-07-08
updated: 2026-07-11
sources: ["[[10.1.2-Score-Matching-on-Discrete-Spaces-notes]]", "[[10.1.3-Sampling-notes]]", "[[10.1.4-Evaluating-Likelihood-notes]]"]
---

# SEDD (Score Entropy Discrete Diffusion)

Lou, Meng & Ermon (2024) — the model assembled from the three pieces built across this module: train with [[concrete-score|denoising score entropy]], sample with the [[discrete-diffusion-sampling|reverse continuous-time Markov chain]], and evaluate with the [[discrete-diffusion-likelihood-bound|weighted score-entropy likelihood bound]]. Architecturally it's a non-causal (BERT/BART-style) transformer that predicts, for a (possibly noised) sequence and noise level $t$, the whole table of concrete-score ratios to every one-token-edit neighbour in a single forward pass.

## Why it exists

[[discrete-generative-modeling|Discrete data breaks every continuous generative recipe]] — flows, GANs, embed-then-round diffusion — leaving autoregressive (GPT-style) transformers as the only method that worked, at the cost of forced left-to-right order, causal attention, slow iterative sampling, and error drift. SEDD generalises the score-matching escape from the intractable normalising constant ([[score-matching]], continuous case) to discrete lattices, removing the need for autoregression's home-turf advantage (tractable normalisation) in the first place.

## Headline results

- **Generation quality:** at matched GPT-2-small/medium scale, SEDD's samples score lower generative perplexity than GPT-2 (judged by a larger model) and quality scales smoothly with sampling-step count (64 steps ≈ fast/GPT-2-ish; 1024–2048 steps ≈ markedly better) — a compute/quality dial autoregressive decoding doesn't offer.
- **Likelihood:** SEDD's perplexity *bound* lands within ~10% of GPT-2's *exact* perplexity across standard zero-shot benchmarks (WikiText2/103, PTB, LAMBADA), and beats pretrained GPT-2 outright on some (notably PTB) — the first non-autoregressive model to seriously contest autoregression on both generation quality and likelihood at this scale.
- **Infilling:** because the reverse process denoises all positions in parallel, SEDD can fix a prompt anywhere in the sequence (beginning, end, or scattered holes) and generate around it — something a strict left-to-right autoregressive model structurally cannot do.

## Practical limits

Sampling and likelihood both route through the matrix exponential of the forward rate matrix $Q$; for a full ~50,000-token vocabulary that exponential is only tractable for structured choices of $Q$ (uniform or absorbing/MASK) with closed-form exponentials. The absorbing/MASK variant empirically gives better perplexity than uniform corruption, because masked intermediate sequences stay on the data manifold ("it was the MASK of times" is still sensible) while uniformly-corrupted intermediates are nonsense.

**Legacy (beyond CS236):** SEDD's recipe was scaled into production-grade [[diffusion-language-models]] (Mercury, Gemini Diffusion, LLaDA) in 2025–26 — it is the direct academic ancestor of that line.

Related: [[concrete-score]], [[discrete-diffusion-sampling]], [[discrete-diffusion-likelihood-bound]], [[discrete-generative-modeling]], [[diffusion-as-hierarchical-vae]], [[autoregressive-models]], [[diffusion-language-models]].
