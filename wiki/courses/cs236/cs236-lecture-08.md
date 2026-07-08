---
type: lecture
status: to-read
tags: [cs236, evaluation, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[8.1.1-Density-Estimation-and-Compression-notes]]", "[[8.1.2-Sample-Quality-notes]]", "[[8.1.3-Evaluating-Latent-Representations-and-Prompting-notes]]"]
---

# CS236 Lecture 8 — Evaluating Generative Models

Covers Module 8.1: **8.1.1** Density Estimation & Compression, **8.1.2** Sample Quality, **8.1.3** Evaluating Latent Representations and Prompting. Having spent the whole course *building* generative models (autoregressive, flows, VAEs, GANs, EBMs, score-based/diffusion), this module asks the deceptively hard question: how do you tell whether one is *better* than another? A classifier is easy to grade — did it get the label right? A generative model has no single well-defined task: density estimation (assign accurate probabilities), sample quality (produce convincing fakes), representation learning (learn useful internal features), and promptability (follow instructions) are four different goals with four different metrics, and they can rank the same two models in opposite orders. A model can produce gorgeous images while assigning them terrible probabilities, and vice versa ([[likelihood-vs-sample-quality]] is this tension as its own concept).

## 8.1.1 — Density Estimation & Compression

The classical goal: accurate probabilities. Score a model by how probable it finds *fresh, unseen* data — the held-out average test log-likelihood, an estimate of $\mathbb E_{p_{\text{data}}}[\log p_\theta(x)]$. (Held-out matters: judging on training data rewards memorisation, like grading students on the exact homework problems they practised.) Maximising this is the same as minimising $\mathrm{KL}(p_{\text{data}}\|p_\theta)$, the gap between reality and the model.

The deep reframing ([[density-estimation-evaluation]]): **likelihood *is* compression.** Shannon: the optimal code assigns short codes to frequent things, long codes to rare ones — ideal length $-\log_2 p_\theta(x)$ bits. (Morse code intuition: 'e', the most common letter, gets the shortest symbol.) A model that predicts data well therefore compresses it well — average code length *equals* negative log-likelihood — so maximising likelihood, minimising KL, and building a better compressor are literally the same act. Perplexity (language models: "the model is as uncertain as if choosing uniformly among $k$ next tokens") and bits-per-dim (images) are this metric in different units. Breaks down for [[variational-autoencoders|VAEs]] (only the [[elbo|ELBO]] lower bound is tractable — you can prove the model is *at least this good*, not *how good*) and [[generative-adversarial-networks|GANs]] (no likelihood at all); KDE approximates a density from samples but dies in high dimensions.

## 8.1.2 — Sample Quality

When likelihood is unavailable or beside the point, judge the *samples*. Gold standard is human perception — HYPE measures the minimum viewing time before people can spot fakes (the longer humans must stare, the better the model) — but it's expensive and blind to memorisation: a model that photocopies its training set fools everyone. Automatic proxies ([[sample-quality-metrics]]) all pull the same move: don't compare raw pixels (two images of the same dog can differ in every pixel); instead pass images through a pre-trained classifier and compare its high-level *features*, which encode semantics.

- **Inception Score**: rewards samples the classifier finds individually unambiguous (each looks clearly like *some* class) and collectively diverse (all classes appear). Flaw: it never looks at real data — a model producing perfect, diverse *clip-art* scores well.
- **Fréchet Inception Distance (FID)**: embed a large batch of real and fake images as two point-clouds in feature space, fit a Gaussian to each, measure the distance between the Gaussians. Lower = better; the de-facto standard.
- **Kernel Inception Distance (KID)**: same idea, but runs a proper MMD [[two-sample-tests|two-sample test]] on the features instead of assuming Gaussian clouds.

None of the three detects memorisation — a training-set photocopier gets a perfect score on all of them.

## 8.1.3 — Evaluating Latent Representations and Prompting

Two more goals. **Representation quality** ([[representation-evaluation]]): "good features" has no task-free universal answer, so measure a chosen aspect — clustering (do latents group by true category? V-measure's purity/completeness), reconstruction fidelity (the lossy-compression view: how much image survives the round trip through the latent?), or **disentanglement** (does each latent dimension control one interpretable factor — one knob for rotation, one for colour, one for size?). The last is provably impossible to guarantee from unlabelled data alone (Locatello et al. 2019): infinitely many entangled representations explain the data equally well.

**Promptability** ([[prompting]]): a language model's only move is next-token prediction, yet writing a task *as text* ("Translate to French: cheese →") and reading the continuation solves it zero/few-shot, no gradient updates. Why does this work? The compression view from 8.1.1 closes the loop: predicting text well *forces* the model to absorb grammar, facts, and reasoning patterns — a good compressor of the internet must implicitly understand it — and prompting is just querying that absorbed structure. Since no single task defines "good LM," evaluation goes holistic (HELM, BIG-bench: many tasks, many axes) rather than one leaderboard number.

## Where this leads

The throughline across all of 8.1: **the metric must match the intended use**, and no scalar is a universal verdict on a generative model. This closes the loop opened in early modules on maximum likelihood ([[density-estimation-evaluation]] cashes out the "MLE = compression" idea concretely) and reconnects to the two-sample-test machinery that trained GANs (`5.1.1`), now repurposed to *evaluate* rather than train.
