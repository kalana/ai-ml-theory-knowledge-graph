---
type: lecture
status: to-read
tags: [cs236, energy-based-models, probability, sampling, mcmc]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.1-Parameterizing-Probability-Distributions-notes]]", "[[6.1.2-Energy-based-Models-EBMs-notes]]", "[[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]", "[[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]"]
---

# CS236 Lecture 6 — Energy-Based Models

Covers Module 6, notes **6.1.1** Parameterizing Probability Distributions, **6.1.2** Energy-Based Models, **6.1.3** Training EBMs with Contrastive Divergence, **6.1.4** Sampling from EBMs with MCMC. The arc: identify normalisation as the single constraint that forces all prior architectural tricks, then adopt the maximally flexible model that refuses to enforce it — and spend the rest of the module learning to train and sample without ever computing the [[partition-function]].

## 6.1.1 — Parameterizing Probability Distributions

A valid distribution needs two properties: **non-negativity** (no negative probabilities) and **normalisation** (all probabilities sum/integrate to exactly 1) ([[6.1.1-Parameterizing-Probability-Distributions-notes]]). Non-negativity is free — wrap any network $f_\theta$ in $\exp$, square, or abs, and the output can never be negative. **Normalisation is the villain.** If you let a neural net output a raw non-negative "unnormalised probability" $g_\theta(x)$ for every possible input $x$, nothing forces those numbers to add up to 1. Their actual total,

$$Z(\theta) = \int g_\theta(x)\, dx,$$

is just "the sum of the network's output over every possible input" — and for images that means summing over more inputs than there are atoms in the universe. It changes every time the weights $\theta$ change, and has no formula you can look up.

**The cake intuition**: probability is one fixed cake. The network hands each $x$ a raw slice size $g_\theta(x)$, but a slice only becomes a *probability* once you know the whole cake: $p_\theta(x) = g_\theta(x)/Z(\theta)$. Saying "my slice is 3" is meaningless until you know whether the cake is size 10 (you got 30%) or size 3000 (you got 0.1%). That denominator is the [[partition-function]].

Two escapes: (A) **divide by $Z(\theta)$ explicitly** — total freedom in $g_\theta$, but you now owe the impossible sum (the EBM path); (B) **build only from pieces that are already normalised**, so the total is 1 by construction — e.g. chain products of per-token conditionals ([[autoregressive-models]]: each factor is a small softmax that sums to 1, and a product of things-that-sum-to-1 sums to 1) or mixtures of Gaussians ([[variational-autoencoders|VAEs]]). Every model in earlier modules took path B, and every one paid in structural rigidity (fixed orderings, invertibility constraints, etc.). Path A is only easy when $g_\theta$ is simple enough for a closed-form $Z$ — Gaussian, exponential, the whole [[exponential-family]] (distributions whose textbook formulas come with the denominator pre-solved). An arbitrary neural net ends that regime.

## 6.1.2 — Energy-Based Models

Commit to $g_\theta(x) = \exp(f_\theta(x))$ for *any* neural net $f_\theta$ ([[energy-based-models|EBM]], [[6.1.2-Energy-based-Models-EBMs-notes]]):

$$p_\theta(x) = \frac{1}{Z(\theta)}\exp(f_\theta(x)), \qquad Z(\theta) = \int \exp(f_\theta(x))\,dx.$$

In words: the network assigns every input a single real-valued *score* $f_\theta(x)$ ("how much does this look like data?"), and probability is proportional to $e^{\text{score}}$. Read $f_\theta$ as a learned **landscape** over the input space: $-f_\theta(x)$ is the **energy** of $x$, and — like a ball rolling downhill — the system prefers low energy. Valleys (low energy, high $f_\theta$) = likely inputs, e.g. realistic faces; hills = garbage noise. Why $\exp$ rather than, say, squaring? Because probabilities span a huge range ($10^{-2}$ vs $10^{-200}$), so working on the *log* scale keeps $f_\theta$'s outputs in a comfortable range (a difference of 10 in $f_\theta$ means $e^{10}\approx 22{,}000\times$ more likely); it also generalises the [[exponential-family]] and matches the Boltzmann / maximum-entropy form from physics.

**Gain:** total architectural freedom — any network, any input type. **Pay:** everything hard stems from not knowing $Z(\theta)$. You can't evaluate $p_\theta(x)$ (need $Z$), can't sample directly ([[markov-chain-monte-carlo|MCMC]] needed), and can't do likelihood training ($\nabla_\theta\log Z$ appears in the gradient). Brute force is hopeless: a binary $32\times32$ image already has $2^{1024}$ configurations to sum over ([[curse-of-dimensionality]]).

But two things **never touch $Z$**, because $Z$ is the same constant for every $x$:

- **Ratios**: $\frac{p_\theta(x_1)}{p_\theta(x_2)} = \exp(f_\theta(x_1)-f_\theta(x_2))$ — the $Z$'s cancel. So you can always answer *"which of these two is more likely?"* even when you can't say how likely either is. That's enough for anomaly detection, denoising ("is the cleaned image more probable?"), and classification.
- **Gradients in $x$**: $\nabla_x \log p_\theta(x) = \nabla_x f_\theta(x)$, the [[score-function|score]] — the constant $\log Z$ has zero slope in $x$. This enables gradient-based sampling (6.1.4).

Softmax classifiers and [[autoregressive-models]] ($Z\equiv1$ by construction) are secretly EBMs. Classic constructions: Ising/MRF denoising, [[product-of-experts|Products of Experts]] (multiply several simple distributions — like intersecting constraints, AND rather than OR), and [[restricted-boltzmann-machines|RBMs]] — the first deep generative models that worked.

## 6.1.3 — Training EBMs with Contrastive Divergence

Maximum likelihood needs $\nabla_\theta\log p_\theta(x_{\text{data}}) = \nabla_\theta f_\theta(x_{\text{data}}) - \nabla_\theta\log Z(\theta)$, and the second term looks fatal — it's the gradient of that impossible sum. The central trick ([[contrastive-divergence]], [[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]): that gradient turns out to equal an *average over the model's own samples* — something we can approximate by drawing a few samples, no sum over all inputs required:

$$\nabla_\theta\log Z(\theta) = \mathbb{E}_{x\sim p_\theta}[\nabla_\theta f_\theta(x)] \;\Rightarrow\; \nabla_\theta\log p_\theta(x_{\text{data}}) = \underbrace{\nabla_\theta f_\theta(x_{\text{data}})}_{\text{positive phase}} - \underbrace{\mathbb{E}_{x\sim p_\theta}[\nabla_\theta f_\theta(x)]}_{\text{negative phase}}.$$

Picture the landscape as a rubber sheet: **lift the sheet where real data lives (positive phase), press it down where the model currently *thinks* data lives (negative phase).** If the model is right, the two tugs cancel and training stops — equilibrium. Replace the average with a single model sample → the **CD gradient** $\nabla_\theta f_\theta(x_{\text{data}}) - \nabla_\theta f_\theta(x_{\text{sample}})$: "push up on a real example, push down on a fake one." Unbiased but noisy. The fake comes from Metropolis-Hastings MCMC, whose acceptance ratio $\min(1, \exp(f_\theta(x') - f_\theta(x)))$ is a probability *ratio* — hence $Z$-free (see above). Worked 1D-Gaussian EBM: the CD update reduces to simply $x_{\text{data}} - x_{\text{sample}}$ — if fakes sit left of the data, nudge the model right. CD is the ancestor of GAN-style "real vs fake" training and the head of the lineage CD → score matching → NCSN → DDPM.

## 6.1.4 — Sampling from EBMs with MCMC

Zooms in on the sampling step CD depends on ([[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]). MCMC's idea: instead of sampling $p_\theta$ directly (impossible), take a *random walk* whose long-run behaviour visits each $x$ in proportion to $p_\theta(x)$. The guarantee comes from **detailed balance**, $p(x)T(x\to x') = p(x')T(x'\to x)$: for every pair of states, the flow of walkers going one way equals the flow coming back — like a crowd at equilibrium where every doorway has equal two-way traffic, so the crowd's distribution stops changing. Any [[markov-chain-monte-carlo|Markov chain]] satisfying it has $p_\theta$ as its stationary distribution. Metropolis-Hastings ("propose a random step; always accept moves uphill in $f_\theta$, accept downhill moves only with probability $e^{\Delta f}$") provably satisfies DB, and $Z$ cancels throughout. But *random-walk* proposals are blind — in high dimensions almost every random direction is bad, so mixing is painfully slow.

**[[langevin-dynamics|Langevin dynamics]]** fixes this by using the [[score-function|score]] $\nabla_x\log p_\theta(x) = \nabla_x f_\theta(x)$ (again $Z$-free) as a compass:

$$x_{t+1} = x_t + \frac{\epsilon^2}{2}\nabla_x\log p_\theta(x_t) + \epsilon\,z_t, \quad z_t\sim\mathcal{N}(0,I).$$

In words: from wherever you stand, take a small step *uphill toward higher probability* (the gradient/drift term), then add a small random jitter (the noise term). The jitter is essential — pure hill-climbing would just park at the nearest peak, whereas jitter makes the walker *explore* the whole distribution in proportion to its probability. The asymmetric scaling (drift $\epsilon^2$, noise $\epsilon$) means that as steps shrink, noise dominates locally, keeping exploration alive. **Unadjusted (ULA)** skips the accept/reject test — slightly biased but fast; **MALA** adds it back for exactness. Even Langevin is too costly to embed inside CD training at scale (an inner sampling loop per gradient step) — motivating the sampling-free [[score-function|score matching]] of Module 7. This five-line loop is, in a straight line, the engine inside every diffusion sampler (Module 10).

## Key throughline

The [[partition-function]] $Z(\theta)$ is the source of all difficulty *and* all flexibility. Prior families avoid it by construction; EBMs embrace it and route around it wherever possible — ratios, $x$-gradients ([[score-function]]), and the expectation-form of $\nabla_\theta\log Z$ ([[contrastive-divergence]]). Sampling ([[langevin-dynamics]]) and score-based training are the bridges from here to score-based and diffusion models.

## Raw notes

- [[6.1.1-Parameterizing-Probability-Distributions-notes]]
- [[6.1.2-Energy-based-Models-EBMs-notes]]
- [[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]
- [[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]
