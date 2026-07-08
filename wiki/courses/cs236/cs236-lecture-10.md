---
type: lecture
status: to-read
tags: [cs236, discrete-data, diffusion, language-models, generative-models]
created: 2026-07-08
updated: 2026-07-08
sources: ["[[10.1.1-Why-Is-Discrete-Modeling-Difficult-notes]]", "[[10.1.2-Score-Matching-on-Discrete-Spaces-notes]]", "[[10.1.3-Sampling-notes]]", "[[10.1.4-Evaluating-Likelihood-notes]]"]
---

# CS236 Lecture 10 — Discrete Diffusion Models

Covers Module 10.1: **10.1.1** Why Is Discrete Modeling Difficult?, **10.1.2** Score Matching on Discrete Spaces, **10.1.3** Sampling, **10.1.4** Evaluating Likelihood. The module's arc: diagnose why every continuous generative trick fails on discrete/lattice data (text!), build a discrete analogue of the score that survives, turn that score into a sampler, and close the loop by showing the same training loss doubles as a likelihood bound — assembling into **SEDD**, the first non-autoregressive model to seriously challenge GPT-2 on both generation quality and perplexity.

## 10.1.1 — Why discrete modeling is hard

The setting: data is a sequence of $d$ tokens, each from a vocabulary of $N$ symbols — a lattice $\{1,\dots,N\}^d$ with no "in between": there is no token 0.7 of the way from *cat* to *dog*. Everything in modules 6–9 leaned on continuity, so [[discrete-generative-modeling|flows, GANs, and embed-then-round diffusion all break]]: flows lose their Jacobian (change-of-variables tracks how a map stretches *volume*, and isolated lattice points have none to stretch); GANs lose their gradient (training needs "nudge the output slightly better," but a discrete output can only *jump* to a different token — no slightly); and embedding tokens into continuous space, diffusing, then rounding lands samples in the sparse void between token embeddings, where rounding is arbitrary. Only [[autoregressive-models|autoregressive]] modelling survives, by a dodge: it never models tokens directly, but the *continuous probability vector* over next tokens (a softmax — continuous, differentiable, safe). Cost of the dodge: one-token-at-a-time generation → drift (errors feed forward and compound), poor fit for non-sequential data, causal-only attention (later context can't inform earlier tokens), and slow sampling. The lecture traces all of these to the intractable normalisation $\sum_x p_\theta(x)=1$ over $N^d$ sequences — the discrete [[partition-function]] again.

## 10.1.2 — The concrete score

Want score matching, but there's no gradient on a lattice. First principles: a derivative is the limit of a *finite difference* — compare here with next-door. On a lattice, "next door" still exists: all sequences differing in exactly one token. So the discrete "score" becomes a table of **neighbour probability ratios** $p(y)/p(x)$ over one-token edits — the [[concrete-score]]. It answers, for every single-token edit, "how many times more (or less) likely would the sequence become?" — e.g. how much better is *the cat sat* than *the cat sag*? Like the continuous score, ratios are $Z$-free (the normaliser cancels), and locality keeps it tractable: only one-edit neighbours, $O(Nd)$ numbers per input, not $O(N^{2d})$. Learned by the **score entropy** loss — consistent, but circular as stated (it references the unknown data ratios). The rescue is the same move as [[denoising-score-matching]]: corrupt data with a *known* noise kernel, and the unknown data ratios drop out in favour of known kernel quantities — **denoising score entropy**.

## 10.1.3 — Sampling via a reverse CTMC

Gaussian noise doesn't exist on a lattice, so [[discrete-diffusion-sampling|diffusion's discrete twin]] replaces "add a little noise" with "randomly flip tokens now and then": a **continuous-time Markov chain** — sequences sit still, then at random moments one token jumps — governed by a rate matrix $Q_t$ whose entries say how eagerly each token mutates into each other (columns sum to zero, off-diagonals non-negative — just bookkeeping that probability is conserved). Run long enough, any text dissolves into gibberish; that's the forward process. The classical result mirrors Anderson's from 7.2.4: the reverse process is also a CTMC, and its rates = concrete score × forward rate — *exactly* the ratios the trained network outputs. Reversing means un-flipping tokens in the statistically right order. Letting several tokens un-jump per step (**$\tau$-leaping**) gives a compute/quality dial autoregression doesn't have (fewer, coarser steps = faster, rougher text), and because denoising touches all positions in parallel with full bidirectional context, principled **infilling** from anywhere in the sequence comes for free.

## 10.1.4 — Evaluating likelihood

Can a model with no explicit density report perplexity? Yes, via a bound: [[discrete-diffusion-likelihood-bound|the same denoising score-entropy loss, reweighted across noise levels, is the diffusion ELBO]] — an upper bound on negative log-likelihood, hence (after exponentiating) a *worst-case* perplexity: "the true perplexity is at most this." Same logic as the VAE [[elbo|ELBO]]: train by making a guaranteed bound tighter. At GPT-2 scale, SEDD's bound lands within ~10% of GPT-2's *exact* perplexity and beats it on some benchmarks — striking, since SEDD is graded on its bound while GPT-2 reports the true number. The caveat: perplexity certifies forward-KL mode coverage ("all real text is deemed plausible"), not immunity from occasional low-probability "leakage" (the model can still sometimes emit junk) — a genuinely separate axis from sample quality, echoing Module 8's theme that no single metric settles quality.

## Where this leads

Assembling all three pieces gives **[[sedd|SEDD]]** (Score Entropy Discrete Diffusion, Lou–Meng–Ermon 2024): a non-causal, BERT-style transformer that trains (denoising score entropy), samples (reverse CTMC), and evaluates likelihood (ELBO bound) through one unified object — the concrete score — closing the loop opened in 10.1.1 by removing autoregression's tractable-likelihood monopoly.
