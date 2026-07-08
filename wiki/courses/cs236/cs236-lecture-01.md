---
type: lecture
status: to-read
tags: [cs236, generative-models, probability, foundations]
created: 2026-07-05
updated: 2026-07-08  # extended 07-05 with §1.1.4; readability pass 07-08
sources: ["[[1.1.1-Introduction-to-Generative-Modelling-notes]]", "[[1.1.2-Curse-of-Dimensionality-and-Bayesian-Networks-notes]]", "[[1.1.3-Generative-vs-Discriminative-Models-notes]]", "[[1.1.4-Neural-Models-and-Continuous-Variables-notes]]"]
---

# CS236 Lecture 1 — Foundations of Generative Modelling

Covers four note sections: **1.1.1** Introduction to Generative Modelling, **1.1.2** Curse of Dimensionality and Bayesian Networks, **1.1.3** Generative vs Discriminative Models, **1.1.4** Neural Models and Continuous Variables.

## 1.1.1 — Introduction to Generative Modelling

A [[generative-models|generative model]] is a probability distribution $p_\theta(x)$ over data, learned from i.i.d. samples of an unknown $p_{\text{data}}$. In plain terms: instead of learning to *label* pictures of dogs, learn what makes something a picture of a dog at all — a scoring rule over every possible image, with realistic ones scoring high — which then lets you *create* new ones by drawing from the distribution. Motto: *"What I understand, I can create"* (inverted Feynman). Contrasts with the physics-based computer-graphics tradition — here the data does the heavy lifting, prior knowledge enters via architecture, loss, and optimizer.

The course organises around **three pillars**:

1. **Representation** — how to define the model family $\{p_\theta\}$: expressive, compact, tractable. Families preview: [[autoregressive-models]], normalising flows, latent variable models (VAEs), implicit models (GANs), energy-based models, score/diffusion models.
2. **Learning** — pick a yardstick $d(p_{\text{data}}, p_\theta)$ measuring "how far is my model from reality?", then minimise it. Different yardsticks breed different model families: KL → maximum likelihood; JS → GANs; score matching → diffusion.
3. **Inference** — what a trained model can do: density estimation ("how plausible is this input?"), sampling (generate new data), unsupervised representation learning (useful internal features). No family does all three efficiently — a central theme.

Probability foundations established here (PMF/PDF, Bernoulli/Categorical, joint/marginal/conditional distributions, [[chain-rule-of-probability]], [[conditional-independence]], Bayes' rule, expectation) are the shared language for the whole course.

Scale of the problem: a phone photo lives in a space of $\sim 10^{800{,}000}$ possible images; ImageNet has $1.5\times10^7$ samples. That ratio should make learning hopeless — the training set covers essentially none of the space. It works only because real data has exploitable **structure** (nearby pixels correlate, faces have two eyes): the model learns the *rules*, not the catalogue.

## 1.1.2 — Curse of Dimensionality and Bayesian Networks

The [[curse-of-dimensionality]]: $n$ binary variables have $2^n$ states; representing the joint distribution as a giant lookup table ("probability of every possible combination") needs $2^n - 1$ numbers — $2^{784}$ for binarised MNIST, beyond any storage. The escape is a progression of structural assumptions, each trading realism for parameters:

| Approach | Parameters | Verdict |
|---|---|---|
| Full table | $2^n - 1$ | Impossible |
| Full independence | $n$ | Tractable but generates noise (pixels ignore each other) |
| Chain rule alone | $2^n - 1$ | Identity — **no savings by itself** |
| First-order Markov | $2n - 1$ | Tractable, too local (each pixel sees only its neighbour) |
| [[bayesian-networks|Bayesian network]] | $O(n \cdot 2^k)$, $k$ = max parents | Tunable middle ground |

Why the chain rule alone saves nothing: rewriting $p(x_1,\dots,x_n)$ as $p(x_1)p(x_2\mid x_1)p(x_3\mid x_1,x_2)\cdots$ is *always true* — an accounting identity, like rewriting a total as a running sum — so it can't remove information; the last factor still conditions on everything. Savings come only from then *dropping* conditioning variables. A Bayesian network (DAG + a conditional table per node) does exactly that: each variable depends only on a few chosen "parents," $p(\mathbf{x}) = \prod_i p(x_i \mid x_{\text{Pa}(i)})$ — always a valid distribution because it's the chain rule with some conditioning dropped per the graph. Supports $O(n)$ density evaluation and [[ancestral-sampling]] (sample parents first, then children — like filling a form top to bottom). Classic worked example: the Koller & Friedman student network ($D, I, G, S, L$: 10 params vs 31 unrestricted).

**Key pivot for the course:** rather than hand-crafting sparse graphs with tabular CPDs (classical PGMs, CS228 territory), CS236 keeps full chain-rule conditioning but replaces tables with neural networks — the network *learns* which of its inputs matter, a "soft," learned conditional independence instead of a hard-wired one. This transition defines deep [[autoregressive-models]] (FVSBN → NADE → RNNs → Transformers, Lecture 2).

## 1.1.3 — Generative vs Discriminative Models

Two factorisations of the same joint (see [[generative-vs-discriminative]]) — two orders of telling one story:

$$p(Y, \mathbf{X}) = \underbrace{p(Y)\,p(\mathbf{X} \mid Y)}_{\text{generative}} = \underbrace{p(\mathbf{X})\,p(Y \mid \mathbf{X})}_{\text{discriminative}}$$

Generative reads "first the cause, then its symptoms" (spam or not → which words appear); discriminative reads "given the symptoms, guess the cause" and never bothers modelling the symptoms themselves.

- **Generative:** [[naive-bayes]] — assume features are independent *once you know the class* (in spam, "free" and "winner" each occur independently); $2n+1$ params; classify via Bayes' rule.
- **Discriminative:** [[logistic-regression]] — model $p(Y\mid\mathbf{X}) = \sigma(\boldsymbol{\alpha}^\top\tilde{\mathbf{x}})$ directly (a weighted vote of features squashed to a probability); never models $p(\mathbf{X})$.

Remarkable asymmetry: **Naive Bayes implies the logistic-regression functional form** (work out NB's log-odds and an LR-shaped formula falls out), but not conversely — NB classifiers are a strict subset of LR classifiers. NB wins on sample efficiency and missing data (unobserved features can simply be summed out); LR wins asymptotically because it needn't respect the (usually false) independence assumption — NB double-counts correlated features like *bank*/*account* in spam, treating two echoes of one clue as two clues.

Why the course takes the generative path anyway: generation, missing-data handling, causal-direction reasoning ($Y \to \mathbf{X}$), anomaly detection via $p(\mathbf{x})$.

**Bridge to Lecture 2:** chain rule + no independence assumptions + neural conditionals = autoregressive models. Logistic regression per conditional gives FVSBN; adding a hidden layer gives NADE.

## 1.1.4 — Neural Models and Continuous Variables

Closes the Lecture 1 arc with the idea that puts the "deep" in deep generative models: **replace tabular CPDs with [[neural-networks]]** — instead of storing an answer for every possible conditioning combination (exponential), learn one function that reads the conditioning values and *computes* the distribution parameters. Condition on everything, keep parameters manageable, and generalise to combinations never seen in training (a table can't; a function interpolates).

- *Coffee-hill anchor:* [[logistic-regression]]'s monotone S-curve can only say "more of this feature → more probable," so it can't draw non-monotonic boundaries (probability up then down as you walk over a hill); one hidden layer with a non-linearity ($\mathbf{h} = f(\mathbf{A}\mathbf{x}+\mathbf{b})$) re-describes the inputs in new coordinates where the hill becomes linearly separable. Universal approximation in principle; depth wins in practice.
- *Neural autoregressive recipe:* chain rule + neural conditionals, with output heads per type (sigmoid for binary, softmax for categories, Gaussian mean-variance for continuous). **This is exactly what GPT-style LLMs do** — predict a distribution over the next token given all previous ones. **Weight tying** (one shared network across positions — recurrent state or masked attention) avoids the per-position parameter explosion ([[autoregressive-models]]).
- *Three ways to fill in conditionals*, side by side: tabular (exact, exponential), Bayesian network (cheap, independence often too strong), neural (flexible, bets on the architecture).
- *[[continuous-random-variables|Continuous variables]]:* PDFs replace tables. Careful: a density value is *not* a probability — any single exact value has probability zero; only the **area** under the curve over a range is a probability, which is why densities can happily exceed 1. Gaussian and uniform introduced. All discrete-world machinery — chain rule, Bayes' rule, [[conditional-independence]], [[ancestral-sampling]] — carries over with sums → integrals.
- *[[latent-variable-models]]:* two-node BN $Z \to X$; a hidden cause you never observe (which cluster, what lighting) whose marginalisation blends simple components into rich marginals. [[gaussian-mixture-models|GMM]] (two-humped heights anchor: mix male/female height Gaussians and the *marginal* is bimodal even though each part is a simple bell) → continuous latent → [[variational-autoencoders|VAE]] preview: $Z \sim \mathcal{N}(0,I)$, decoder networks pick each Gaussian's centre/width; marginal = a mixture of infinitely many Gaussians, one per value of $z$. ELBO and reparameterisation deferred to Lecture 3.

## Raw notes

- [[1.1.1-Introduction-to-Generative-Modelling-notes]]
- [[1.1.2-Curse-of-Dimensionality-and-Bayesian-Networks-notes]]
- [[1.1.3-Generative-vs-Discriminative-Models-notes]]
- [[1.1.4-Neural-Models-and-Continuous-Variables-notes]]
