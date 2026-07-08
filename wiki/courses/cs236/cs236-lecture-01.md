---
type: lecture
status: to-read
tags: [cs236, generative-models, probability, foundations]
created: 2026-07-05
updated: 2026-07-05  # extended same day with §1.1.4
sources: ["[[1.1.1-Introduction-to-Generative-Modelling-notes]]", "[[1.1.2-Curse-of-Dimensionality-and-Bayesian-Networks-notes]]", "[[1.1.3-Generative-vs-Discriminative-Models-notes]]", "[[1.1.4-Neural-Models-and-Continuous-Variables-notes]]"]
---

# CS236 Lecture 1 — Foundations of Generative Modelling

Covers four note sections: **1.1.1** Introduction to Generative Modelling, **1.1.2** Curse of Dimensionality and Bayesian Networks, **1.1.3** Generative vs Discriminative Models, **1.1.4** Neural Models and Continuous Variables.

## 1.1.1 — Introduction to Generative Modelling

A [[generative-models|generative model]] is a probability distribution $p_\theta(x)$ over data, learned from i.i.d. samples of an unknown $p_{\text{data}}$. Motto: *"What I understand, I can create"* (inverted Feynman). Contrasts with the physics-based computer-graphics tradition — here the data does the heavy lifting, prior knowledge enters via architecture, loss, and optimizer.

The course organises around **three pillars**:

1. **Representation** — how to define the model family $\{p_\theta\}$: expressive, compact, tractable. Families preview: [[autoregressive-models]], normalising flows, latent variable models (VAEs), implicit models (GANs), energy-based models, score/diffusion models.
2. **Learning** — minimise a divergence $d(p_{\text{data}}, p_\theta)$. KL → maximum likelihood; JS → GANs; score matching → diffusion.
3. **Inference** — what a trained model can do: density estimation, sampling, unsupervised representation learning. No family does all three efficiently — a central theme.

Probability foundations established here (PMF/PDF, Bernoulli/Categorical, joint/marginal/conditional distributions, [[chain-rule-of-probability]], [[conditional-independence]], Bayes' rule, expectation) are the shared language for the whole course.

Scale of the problem: a phone photo lives in a space of $\sim 10^{800{,}000}$ possible images; ImageNet has $1.5\times10^7$ samples. Only exploitable **structure** in real data makes this learnable.

## 1.1.2 — Curse of Dimensionality and Bayesian Networks

The [[curse-of-dimensionality]]: $n$ binary variables have $2^n$ states; a full joint table needs $2^n - 1$ parameters ($2^{784}$ for binarised MNIST). The escape is a progression of structural assumptions:

| Approach | Parameters | Verdict |
|---|---|---|
| Full table | $2^n - 1$ | Impossible |
| Full independence | $n$ | Tractable but generates noise |
| Chain rule alone | $2^n - 1$ | Identity — **no savings by itself** |
| First-order Markov | $2n - 1$ | Tractable, too local |
| [[bayesian-networks|Bayesian network]] | $O(n \cdot 2^k)$, $k$ = max parents | Tunable middle ground |

A Bayesian network (DAG + CPD per node) factorises $p(\mathbf{x}) = \prod_i p(x_i \mid x_{\text{Pa}(i)})$ — always a valid distribution because it's the chain rule with conditioning variables dropped per the graph's conditional independencies. Supports $O(n)$ density evaluation and [[ancestral-sampling]]. Classic worked example: the Koller & Friedman student network ($D, I, G, S, L$: 10 params vs 31 unrestricted).

**Key pivot for the course:** rather than hand-crafting sparse graphs with tabular CPDs (classical PGMs, CS228 territory), CS236 keeps full chain-rule conditioning but replaces tables with neural networks — a "soft," *learned* conditional independence. This transition defines deep [[autoregressive-models]] (FVSBN → NADE → RNNs → Transformers, Lecture 2).

## 1.1.3 — Generative vs Discriminative Models

Two factorisations of the same joint (see [[generative-vs-discriminative]]):

$$p(Y, \mathbf{X}) = \underbrace{p(Y)\,p(\mathbf{X} \mid Y)}_{\text{generative}} = \underbrace{p(\mathbf{X})\,p(Y \mid \mathbf{X})}_{\text{discriminative}}$$

- **Generative:** [[naive-bayes]] — features conditionally independent given the class; $2n+1$ params; classify via Bayes' rule.
- **Discriminative:** [[logistic-regression]] — model $p(Y\mid\mathbf{X}) = \sigma(\boldsymbol{\alpha}^\top\tilde{\mathbf{x}})$ directly; never models $p(\mathbf{X})$.

Remarkable asymmetry: **Naive Bayes implies the logistic-regression functional form** (via the log-odds derivation), but not conversely — NB classifiers are a strict subset of LR classifiers. NB wins on sample efficiency and missing data (marginalise unobserved features); LR wins asymptotically because it needn't respect the (usually false) conditional-independence assumption — no "double-counting" of correlated features like *bank*/*account* in spam.

Why the course takes the generative path anyway: generation, missing-data handling, causal-direction reasoning ($Y \to \mathbf{X}$), anomaly detection via $p(\mathbf{x})$.

**Bridge to Lecture 2:** chain rule + no independence assumptions + neural conditionals = autoregressive models. Logistic regression per conditional gives FVSBN; adding a hidden layer gives NADE.

## 1.1.4 — Neural Models and Continuous Variables

Closes the Lecture 1 arc with the idea that puts the "deep" in deep generative models: **replace tabular CPDs with [[neural-networks]]** — a learned function reads the conditioning values and outputs distribution parameters. Condition on everything, keep parameters manageable, generalise to unseen configurations.

- *Coffee-hill anchor:* [[logistic-regression]]'s monotone S-curve can't draw non-monotonic boundaries; one hidden layer with a non-linearity ($\mathbf{h} = f(\mathbf{A}\mathbf{x}+\mathbf{b})$) makes the hill linearly separable in feature space. Universal approximation in principle; depth wins in practice.
- *Neural autoregressive recipe:* chain rule + neural conditionals, with output heads per type (sigmoid / softmax / Gaussian mean-variance). **This is exactly what GPT-style LLMs do.** **Weight tying** (one shared network across positions — recurrent state or masked attention) avoids the per-position parameter explosion ([[autoregressive-models]]).
- *Three ways to fill in conditionals*, side by side: tabular (exact, exponential), Bayesian network (cheap, independence often too strong), neural (flexible, bets on the architecture).
- *[[continuous-random-variables|Continuous variables]]:* PDFs replace tables (density ≠ probability — only area is); Gaussian and uniform introduced. All discrete-world machinery — chain rule, Bayes' rule, [[conditional-independence]], [[ancestral-sampling]] — carries over with sums → integrals.
- *[[latent-variable-models]]:* two-node BN $Z \to X$; marginalising a hidden cause blends simple components into rich marginals. [[gaussian-mixture-models|GMM]] (two-humped heights anchor) → continuous latent → [[variational-autoencoders|VAE]] preview: $Z \sim \mathcal{N}(0,I)$, decoder networks pick each Gaussian's centre/width; marginal = infinite mixture. ELBO and reparameterisation deferred to Lecture 3.

## Raw notes

- [[1.1.1-Introduction-to-Generative-Modelling-notes]]
- [[1.1.2-Curse-of-Dimensionality-and-Bayesian-Networks-notes]]
- [[1.1.3-Generative-vs-Discriminative-Models-notes]]
- [[1.1.4-Neural-Models-and-Continuous-Variables-notes]]
