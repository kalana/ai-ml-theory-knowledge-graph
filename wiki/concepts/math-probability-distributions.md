---
type: concept
flagged-updated: true
tags: [foundations, mathematics, probability]
created: 2026-07-13
updated: 2026-07-13
sources: []
---

# Probability Distributions

A **probability distribution** is the complete rulebook that says *how likely each possible outcome of a random quantity is*. It is the single most foundational object in this vault: every generative model is, at heart, an attempt to learn a probability distribution over data (images, text, audio) — see [[generative-models]]. This page explains what a distribution *is* from first principles; the continuous case has its own subtleties covered in [[math-probability-density]], and the task of *recovering* a distribution from examples is [[density-estimation]]. (Standard probability theory — no single ingested source; every symbol has a spoken form in [[math-symbols-reference]].)

## The pieces: outcomes, sample space, events

Start with an experiment whose result is uncertain — a coin flip, a die roll, tomorrow's temperature.

- An **outcome** is one possible result (the coin shows *heads*; the die shows *4*).
- The **sample space** $\Omega$ is the set of *all* possible outcomes ($\{$heads, tails$\}$; $\{1,2,3,4,5,6\}$).
- An **event** is any collection of outcomes you might ask about ("the die is even" $=\{2,4,6\}$).
- A **random variable** $X$ is a number attached to the outcome (for a die, $X$ is just the face value; for a coin, we might set heads $=1$, tails $=0$).

A distribution then assigns a probability — a number in $[0,1]$ — to outcomes (or events), following two unbreakable rules:

1. **Non-negativity**: no probability is negative.
2. **Normalisation**: the probabilities of all outcomes add up to exactly $1$ (*something* must happen).

Plain reading: probability is like dividing a single fixed cake among the outcomes — each slice is non-negative, and the slices together are the whole cake, no more, no less. (This is the same "total mass = 1" bookkeeping that reappears everywhere in the vault, e.g. the [[partition-function|partition function]]'s job of making an energy model sum to 1.)

## Discrete distributions — the PMF

When outcomes are countable (coin, die, word tokens, pixel categories), the distribution is a **probability mass function (PMF)**, written $P(X=x)$ or $p(x)$: it hands each outcome its slice of probability directly.

$$P(X=x)\ge 0 \quad\text{for every }x, \qquad \sum_x P(X=x) = 1.$$

Plain reading: list every outcome, give each a non-negative weight, make the weights total 1.

A **fair six-sided die** is the simplest example — every face gets the same $1/6$:

![[dist-pmf-die.svg]]

The six bars are equal (that's what "fair" means) and they sum to $1$. A **biased** die would just have unequal bars that still sum to $1$. Other everyday discrete distributions: the **Bernoulli** (a single yes/no trial with probability $p$ of success — one weighted coin), the **binomial** (how many heads in $n$ flips), and the **categorical** (a $K$-sided die — the workhorse for language models choosing the next token out of a vocabulary).

For **height = probability** in the discrete world, you can read a single bar's height directly as the chance of that outcome. That stops being true the moment outcomes become continuous — the crucial twist explained next.

## Continuous distributions — height becomes density

For real-valued quantities (a temperature, a pixel intensity, a height in cm) there are *uncountably many* outcomes, and the probability of landing on any *exact* value is zero — there is no room to give every point a positive slice and still total 1. So instead of a mass function we use a smooth curve, the **probability density function (PDF)** $p(x)$, and probability becomes **area under the curve**, not the height of a bar:

$$p(x)\ge 0, \qquad \int_{-\infty}^{\infty} p(x)\,dx = 1, \qquad P(a\le X\le b)=\int_a^b p(x)\,dx.$$

The discrete PMF and the continuous PDF are the two faces of the same idea — assign non-negative weight, total 1 — differing only in *sum vs. integral* and *height-is-probability vs. area-is-probability*:

![[dist-discrete-vs-continuous.svg]]

Everything special about the continuous case — why the curve's height can exceed 1, why only area counts — lives on the dedicated page [[math-probability-density]]. The key structural fact from [[continuous-random-variables]] is that *all* the machinery (Bayes' rule, [[chain-rule-of-probability|the chain rule]], [[conditional-independence]]) carries over unchanged: just swap $\sum$ for $\int$ and PMF for PDF.

## The CDF — a distribution's "running total"

An equivalent way to describe *any* distribution (discrete or continuous) is the **cumulative distribution function (CDF)**:

$$F(x) = P(X\le x).$$

Plain reading: "what's the probability the value comes out at $x$ or below?" It starts at $0$ on the far left, climbs to $1$ on the far right, and never goes down. For a discrete variable it jumps up by $P(X=x)$ at each outcome (a staircase); for a continuous one it rises smoothly, and its slope *is* the density, $F'(x)=p(x)$. The CDF is what you invert to *sample* from a distribution (feed in a uniform random number, read off the value) — the trick behind [[ancestral-sampling]] and the dimension-wise steps inside [[maf-iaf|flow]] samplers.

## Joint, marginal, conditional

Real data has many variables at once (all the pixels of an image), so we need a **joint distribution** $p(x_1,\dots,x_n)$ over all of them together. From a joint you can always recover:

- a **marginal** — the distribution of one variable ignoring the rest, by summing/integrating the others out: $p(x_1)=\sum_{x_2}p(x_1,x_2)$;
- a **conditional** — the distribution of one variable *given* another is fixed: $p(x_1\mid x_2)=p(x_1,x_2)/p(x_2)$.

These three (joint, marginal, conditional) plus the [[chain-rule-of-probability|chain rule]] are the entire grammar generative models are built from — an [[autoregressive-models|autoregressive model]] factorises the joint into a product of conditionals; a [[latent-variable-models|latent-variable model]] gets the data marginal by integrating a latent out.

## Why this is the foundation of the whole vault

Data is modelled as samples from an unknown true distribution $p_{\text{data}}$. A generative model is a second distribution $p_\theta$ with tunable knobs $\theta$, and *training* means bending $p_\theta$ until it matches $p_{\text{data}}$ (formally, minimising [[kl-divergence-and-mle|KL divergence]] / maximising likelihood). To *use* the fitted distribution you either **evaluate** it (how much probability does it give held-out data — [[density-estimation-evaluation]]) or **sample** from it (generate new data). Distributions are the noun; everything else in the vault is a verb acting on them.

Related: [[math-probability-density]], [[density-estimation]], [[continuous-random-variables]], [[chain-rule-of-probability]], [[generative-models]], [[gaussian-mixture-models]], [[math-symbols-reference]].
