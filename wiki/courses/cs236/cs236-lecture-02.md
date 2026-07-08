---
type: lecture
status: to-read
tags: [cs236, autoregressive-models, foundations, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.1-FVSBN-notes]]", "[[2.1.2-NADE-notes]]", "[[2.1.3-Autoregressive-Models-vs-Autoencoders-notes]]", "[[2.1.4-Attention-based-Models-vs-RNNs-notes]]", "[[2.2.1-KL-Divergence-and-Maximum-Likelihood-notes]]", "[[2.2.2-Monte-Carlo-Estimation-and-Training-notes]]"]
---

# CS236 Lecture 2 — Autoregressive Architectures & How to Train Them

Covers Module 2. **2.1** builds the autoregressive architecture progression from first principles (2.1.1–2.1.4: FVSBN, NADE, MADE/RNNs, attention/PixelCNN). **2.2** answers the question every one of those models begs — how do you actually pick $\theta$? (2.2.1 KL divergence & MLE, 2.2.2 Monte Carlo estimation & SGD). This lecture fills the gap between Lecture 1's foundations and Lecture 6's energy-based models: it's the detailed working-out of "chain rule + neural conditionals" first previewed in `cs236-lecture-01`.

## 2.1.1 — FVSBN

The simplest [[autoregressive-models|autoregressive model]]: apply the [[chain-rule-of-probability|chain rule]] with no independence assumptions, fill every conditional with plain [[logistic-regression]]. [[fvsbn|FVSBN]] is exact to score and sample, $O(n^2)$ parameters, but linear conditionals produce blurry samples — the weakness every later model exists to fix.

## 2.1.2 — NADE

[[nade|NADE]] upgrades each conditional to a one-hidden-layer network but **ties the first-layer weights** across all positions — $O(nd)$ parameters (not $O(n^2d)$), a free running-sum speed-up, and real non-linear expressiveness for nearly the cost of FVSBN.

## 2.1.3 — Autoregressive Models vs. Autoencoders (MADE, RNNs)

An autoregressive model and a plain autoencoder are almost the same computation graph — the only difference is the autoencoder is allowed to cheat by looking at the answer. [[made|MADE]] fixes this with **[[causal-masking]]**: rank every unit and keep only "uphill" wires, so a single masked feedforward pass produces all $n$ conditionals at once (same loss, one pass instead of $n$). The alternative route, the **RNN**, reuses one small weight set swept across positions via a running hidden state — $O(1)$ parameters in sequence length, but sequential to train and a fixed-size bottleneck.

## 2.1.4 — Attention vs. RNNs (Transformers, PixelCNN)

[[self-attention|Attention]] removes the RNN's bottleneck by letting each position read directly from the most relevant earlier positions (query/key/value, causally masked) — parallel to train, sequential only at sampling. For images, [[pixelrnn-pixelcnn|PixelCNN]] applies the same masking idea to convolutions (Mask A/B), fixing a subtle "blind spot" bug with a two-stack architecture (Gated PixelCNN). A concrete payoff of exact likelihoods: PixelCNN's $\log p_\theta(x)$ can flag adversarial images — though not out-of-distribution data reliably.

## 2.2.1 — KL Divergence and Maximum Likelihood

[[kl-divergence-and-mle|Minimising forward KL]] $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ is exactly maximum likelihood, with a compression interpretation (KL = wasted bits from using the wrong code) and a mode-covering vs. mode-seeking distinction between forward and reverse KL that recurs throughout the course (VAEs, GANs).

## 2.2.2 — Monte Carlo Estimation and Training

[[monte-carlo-estimation|Two nested Monte Carlo approximations]] make MLE practical: sample averages estimate the (otherwise unknowable) expected log-likelihood, and mini-batch averages estimate the (otherwise too-expensive) gradient — stochastic gradient descent. The bias-variance trade-off frames every architectural choice in 2.1 (FVSBN's high bias, an unconstrained model's high variance, weight-tying as a variance-reduction move).

## Where this leads

This lecture is the toolkit every later autoregressive-adjacent model reuses: [[causal-masking]] resurfaces in diffusion U-Nets' architecture choices are not causal, but attention itself is everywhere (Transformers condition diffusion models on text — see `9.1.5`); [[kl-divergence-and-mle]] is the seed that [[score-matching]] and the VAE ELBO both grow from when likelihood becomes intractable.
