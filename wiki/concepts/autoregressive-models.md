---
type: concept
flagged-updated: true
tags: [generative-models, autoregressive, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Autoregressive Models

Generative models that apply the [[chain-rule-of-probability]] with **no** [[conditional-independence]] assumptions, parameterising each conditional with a neural network ([[cs236-lecture-01]]):

$$p_\theta(x_1, \ldots, x_n) = \prod_{i=1}^{n} p_\theta(x_i \mid x_{<i})$$

The recipe distilled from Lecture 1: (1) chain rule decomposes the joint; (2) skip hard independence assumptions; (3) replace exponentially large tabular CPDs ([[bayesian-networks]]) with compact shared-weight [[neural-networks]] — a "soft," learned form of conditional independence that tames the [[curse-of-dimensionality]].

Each network reads $x_{<i}$ and outputs the parameters of a distribution over $x_i$: sigmoid probability (binary), **softmax** vector (categorical, e.g. next token from a 50k vocabulary), or Gaussian mean/variance ([[continuous-random-variables|continuous]]). **Weight tying** is essential — one shared network across all positions (recurrent state in RNNs, masked attention in Transformers) rather than a separate network per conditional ([[cs236-lecture-01]], §1.1.4).

## Properties

- **Density evaluation: exact and tractable** — multiply (or sum logs of) the conditionals. Best-in-class for likelihoods, anomaly detection, compression.
- **Sampling: exact but sequential** — [[ancestral-sampling]], one variable at a time; slow for large $n$.
- **Ordering:** any order is valid; raster order for images, temporal order for text are standard.

## The architecture progression (full detail: CS236 Lecture 2)

| Model | Conditional parameterisation | Params | Notes |
|---|---|---|---|
| [[fvsbn|FVSBN]] | [[logistic-regression]] per conditional, unshared | $O(n^2)$ | linear ⇒ blurry |
| [[nade|NADE]] | one hidden layer, **tied** first-layer weights | $O(nd)$ | running-sum speed-up |
| [[made|MADE]] | masked feedforward autoencoder ([[causal-masking]]) | $O(n^2)$-ish | all conditionals, one pass |
| RNNs (see [[made]]) | recurrent state $h_t$ summarises $x_{<i}$ | $O(1)$ in $n$ | sequential to train, fixed bottleneck |
| [[self-attention|Transformers]] | causally-masked attention over all of $x_{<i}$ | — | parallel to train, $O(n^2)$ attention cost |
| [[pixelrnn-pixelcnn|PixelCNN/PixelRNN]] | masked convolutions / RNN over pixels | — | image analogue of MADE/RNN |

Modern LLMs and image generators like PixelCNN are autoregressive models in exactly this sense — GPT-style models are literally chain rule + Transformer-parameterised next-token conditionals ([[generative-models]], [[cs236-lecture-01]] §1.1.4). Training every one of these is [[kl-divergence-and-mle|maximum likelihood]], made practical via [[monte-carlo-estimation|Monte Carlo estimation and SGD]].

**A second life as a flow:** a *continuous* autoregressive model with Gaussian conditionals, sampled via reparameterisation, is exactly a [[normalizing-flows|normalizing flow]] with a triangular Jacobian — see [[maf-iaf|MAF and IAF]] for the two readings (condition on earlier data vs. earlier noise) and the fast-sampling/fast-likelihood trade-off that falls out of the choice.

**Why it's the only thing that works on discrete data:** for text, DNA, and other lattice-valued data, autoregression's chain-rule factorisation is what makes the intractable $\sum_x p_\theta(x)=1$ normalisation feasible at all — each conditional only needs to sum to 1 over the vocabulary, not over all $N^d$ sequences. See [[discrete-generative-modeling]] for why flows, GANs, and embed-then-round diffusion all fail where autoregression succeeds, and [[sedd]] for a non-autoregressive model that finally challenges it on its own turf.
