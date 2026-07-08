---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, probability]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.1-Parameterizing-Probability-Distributions-notes]]", "[[6.1.2-Energy-based-Models-EBMs-notes]]"]
---

# Partition Function $Z(\theta)$

The **partition function** is the total volume of an unnormalised model, the denominator that turns a non-negative score into a probability:

$$Z(\theta) = \int g_\theta(x)\, dx \quad\text{(or } \textstyle\sum_x g_\theta(x)\text{)}, \qquad p_\theta(x) = \frac{g_\theta(x)}{Z(\theta)}.$$

Plain reading: the network hands every possible input a raw positive number ("how data-like is this?"); $Z$ is what those numbers add up to across *all* possible inputs, and dividing by it converts raw scores into fractions that sum to 1 — i.e. probabilities.

For an [[energy-based-models|EBM]], $g_\theta(x) = \exp(f_\theta(x))$ and $\log Z(\theta)$ is the **log-partition function** (the $A(\theta)$ of the [[exponential-family]]). The name is borrowed from statistical physics.

## The cake intuition

Total probability mass is **one fixed cake** ([[6.1.1-Parameterizing-Probability-Distributions-notes]]). Each $x$ gets a slice $g_\theta(x)$; the actual probability is the *fraction* of cake, $g_\theta(x)/Z(\theta)$. Making one slice bigger must shrink others — that is the whole point of normalisation. Trouble: a generic network "bakes more cake" as $\theta$ changes, because $Z(\theta)$ itself moves. **A probability is a fraction of the total volume, so to be a probability you must know your denominator.**

## Why it is the villain

For a generic network the integral (i) depends strongly on $\theta$, (ii) has no closed form, and (iii) is not $1$. Computing it by brute force is exponential in dimension — a binary $32\times32$ image gives $2^{1024}\approx 10^{308}$ terms, more than atoms in the universe ([[curse-of-dimensionality]]). Note $Z$ integrates out $x$ but still depends on $\theta$ because the *integrand* $g_\theta$ does.

## When $Z$ is easy

Closed form for restricted $g_\theta$: Gaussian $\big(Z=\sqrt{2\pi\sigma^2}\big)$, exponential $\big(Z=1/\lambda\big)$, and the whole [[exponential-family]] $g_\theta(x)=h(x)\exp(\theta\cdot T(x))$. Also trivially $Z\equiv1$ when you *compose normalised pieces* — products of conditionals ([[autoregressive-models]]) or mixtures ([[variational-autoencoders|VAEs]]). Softmax is the case where $Z$ is a cheap sum over $K$ classes.

## Living without it

- **Ratios and $x$-gradients are $Z$-free** — $Z$ cancels: $p_\theta(x)/p_\theta(x') = \exp(f_\theta(x)-f_\theta(x'))$ and $\nabla_x\log p_\theta = \nabla_x f_\theta$ ([[score-function]]).
- **Training:** $\nabla_\theta \log Z(\theta) = \mathbb{E}_{x\sim p_\theta}[\nabla_\theta f_\theta(x)]$ — an expectation, so Monte-Carlo–able ([[contrastive-divergence]]).
- **Sampling** needs [[markov-chain-monte-carlo|MCMC]], whose acceptance ratios also cancel $Z$.
- **Post-hoc evaluation** of true likelihoods still needs $Z$ — approximated by Annealed Importance Sampling.

Related: [[energy-based-models]], [[exponential-family]], [[contrastive-divergence]], [[curse-of-dimensionality]].
