---
type: lecture
status: to-read
tags: [cs236, autoregressive-models, foundations, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[2.1.1-FVSBN-notes]]", "[[2.1.2-NADE-notes]]", "[[2.1.3-Autoregressive-Models-vs-Autoencoders-notes]]", "[[2.1.4-Attention-based-Models-vs-RNNs-notes]]", "[[2.2.1-KL-Divergence-and-Maximum-Likelihood-notes]]", "[[2.2.2-Monte-Carlo-Estimation-and-Training-notes]]"]
---

# CS236 Lecture 2 — Autoregressive Architectures & How to Train Them

Covers Module 2. **2.1** builds the autoregressive architecture progression from first principles (2.1.1–2.1.4: FVSBN, NADE, MADE/RNNs, attention/PixelCNN). **2.2** answers the question every one of those models begs — how do you actually pick $\theta$? (2.2.1 KL divergence & MLE, 2.2.2 Monte Carlo estimation & SGD). This lecture fills the gap between Lecture 1's foundations and Lecture 6's energy-based models: it's the detailed working-out of "chain rule + neural conditionals" first previewed in `cs236-lecture-01`.

The autoregressive idea in one sentence: generate data one piece at a time, each piece predicted from all the pieces so far — like writing a sentence word by word, where each word's probability depends on everything already written.

## 2.1.1 — FVSBN

The simplest [[autoregressive-models|autoregressive model]]: apply the [[chain-rule-of-probability|chain rule]] with no independence assumptions (every pixel conditions on *all* previous pixels), and fill every conditional with plain [[logistic-regression]] — a weighted vote over the pixels seen so far, squashed to a probability. [[fvsbn|FVSBN]] is exact to score and sample, $O(n^2)$ parameters (each position gets its own weight vector over its predecessors), but a *linear* vote can only express "more of pixel 3 → more likely pixel 7 is on" — no interactions, no if-then structure — producing blurry samples. That weakness is what every later model exists to fix.

## 2.1.2 — NADE

[[nade|NADE]] upgrades each conditional to a one-hidden-layer network but **ties the first-layer weights** across all positions — every conditional reuses the same learned pixel-features rather than learning its own from scratch. Payoff: $O(nd)$ parameters (not $O(n^2d)$), a free running-sum speed-up (the shared hidden pre-activation for position $i+1$ is position $i$'s plus one extra term — compute all $n$ conditionals for the price of one), and real non-linear expressiveness for nearly the cost of FVSBN.

## 2.1.3 — Autoregressive Models vs. Autoencoders (MADE, RNNs)

An autoregressive model and a plain autoencoder are almost the same computation graph — the only difference is the autoencoder is allowed to cheat: when predicting pixel 5 it can *look at pixel 5* through its hidden layer, so "reconstruct your input" is trivially solvable and teaches nothing about generation. [[made|MADE]] fixes this with **[[causal-masking]]**: assign every hidden unit a rank and delete (mask to zero) any connection that would let information flow from a position to itself or backwards — keep only "uphill" wires. Result: a single masked feedforward pass produces all $n$ conditionals at once, each provably seeing only its legal past (same loss as the sequential model, one pass instead of $n$). The alternative route, the **RNN**, reuses one small weight set swept across positions, carrying a running summary (hidden state) of everything so far — $O(1)$ parameters in sequence length, but training is inherently sequential (each step waits for the previous summary) and the fixed-size summary is a bottleneck: everything relevant about a long past must be squeezed into one vector.

## 2.1.4 — Attention vs. RNNs (Transformers, PixelCNN)

[[self-attention|Attention]] removes the RNN's bottleneck by letting each position look back *directly* at the most relevant earlier positions instead of through a squeezed summary — each position broadcasts a query ("I'm looking for a subject noun"), earlier positions advertise keys ("I'm a noun"), and matching pairs exchange values; causal masking keeps the lookups past-only. Parallel to train (all positions at once), sequential only at sampling. For images, [[pixelrnn-pixelcnn|PixelCNN]] applies the same masking idea to convolutions (Mask A/B — zero out the kernel weights that would peek at not-yet-generated pixels), fixing a subtle "blind spot" bug (naively stacked masked kernels systematically miss a wedge of the image) with a two-stack architecture (Gated PixelCNN). A concrete payoff of exact likelihoods: PixelCNN's $\log p_\theta(x)$ can flag adversarial images — though not out-of-distribution data reliably.

## 2.2.1 — KL Divergence and Maximum Likelihood

How to pick $\theta$: make the model assign high probability to what actually happened. [[kl-divergence-and-mle|Minimising forward KL]] $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ — the average log-gap between reality's probabilities and the model's, weighted by reality — is exactly maximum likelihood, with a compression interpretation (KL = bits wasted by compressing with the wrong codebook). The forward/reverse distinction matters and recurs all course: **forward KL is mode-covering** (reality averages the penalty, so the model must give *every* real thing some probability — miss a mode and pay dearly; safe but blurry) while **reverse KL is mode-seeking** (the model averages it, so it can drop whole modes as long as what it does produce is plausible; sharp but incomplete) — the hidden root of "MLE-trained models are blurry, GANs are sharp but mode-collapse" (VAEs, GANs).

## 2.2.2 — Monte Carlo Estimation and Training

[[monte-carlo-estimation|Two nested Monte Carlo approximations]] make MLE practical. The ideal objective is an average over the *true* distribution — unknowable — so approximate it by the average over your samples, i.e. the training set (polling logic: a random sample's average estimates the population's). Then the gradient over the whole training set is itself too expensive per step, so approximate *that* by a random mini-batch — stochastic gradient descent: each step follows a noisy but on-average-correct arrow. The bias–variance trade-off frames every architectural choice in 2.1: FVSBN's linear conditionals = high bias (can't fit reality no matter how much data), an unconstrained model = high variance (fits the quirks of your particular sample), weight-tying = a variance-reduction move (fewer parameters to estimate from the same data).

## Where this leads

This lecture is the toolkit every later autoregressive-adjacent model reuses: [[causal-masking]] resurfaces in diffusion U-Nets' architecture choices are not causal, but attention itself is everywhere (Transformers condition diffusion models on text — see `9.1.5`); [[kl-divergence-and-mle]] is the seed that [[score-matching]] and the VAE ELBO both grow from when likelihood becomes intractable.
