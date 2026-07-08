---
type: concept
flagged-updated: true
tags: [cs236, discrete-data, diffusion, evaluation, elbo]
created: 2026-07-08
updated: 2026-07-08
sources: ["[[10.1.4-Evaluating-Likelihood-notes]]"]
---

# Discrete Diffusion's Likelihood (Perplexity) Bound

Discrete diffusion can now be trained ([[concrete-score]]) and sampled ([[discrete-diffusion-sampling]]), but "the samples look good" is a soft verdict. Autoregressive models own a hard, reproducible number — **perplexity** — because their chain-rule factorisation makes $\log p_\theta(x)$ an exact sum. This note shows that the denoising score-entropy loss is secretly a (weighted) upper bound on negative log-likelihood, handing diffusion a comparable number for free ([[10.1.4-Evaluating-Likelihood-notes]]).

## Perplexity, and why it's an upper bound away from reach

$$\mathrm{PPL}(x) = \exp\left(-\tfrac1d\log p_\theta(x_1,\dots,x_d)\right).$$

Perplexity in words: "the model is as uncertain as if it were choosing uniformly among $k$ next tokens" — lower is better. A diffusion model has no closed-form $p_\theta(x)$, so exact perplexity is out of reach — but any computable upper bound $\mathcal B(x) \ge -\log p_\theta(x)$ gives a *worst-case* perplexity, $\mathrm{PPL}(x)\le\exp(\mathcal B(x)/d)$ ("the true number is at most this"), because $\exp$ is monotonic.

## The bound is the diffusion ELBO — in disguise

Treat the whole forward-then-reverse diffusion as one giant VAE: the forward noising CTMC is the *encoder*, the learned reverse CTMC is the *decoder*, exactly the reading in [[vae-autoencoder-perspective]]. The [[elbo|ELBO]] for that pair is a lower bound on $\log p(x)$ — equivalently an upper bound on NLL — and when the algebra is ground through, it collapses to precisely the **denoising score-entropy loss** from [[concrete-score]], carrying one extra time-weighting by the forward rate matrix $Q_t$:

$$-\log p_\theta^{\text{gen}}(x) \;\le\; \int_0^T \mathbb E_{x_t}\Big[\textstyle\sum_y Q_t(x_t,y)\,\ell_{\text{SE}}(s_\theta(x_t,t),x_t,y)\Big]dt \;+\; C,$$

with $C$ a known constant. No new quantity needs estimating — evaluating the bound is the training loss with the $Q_t$ weight made explicit, integrated over noise levels and exponentiated. This exactly mirrors continuous diffusion, where the denoising objective is a reweighted VLB.

## Empirical headline

At GPT-2-small/medium scale on OpenWebText, SEDD's perplexity *bound* lands within ~10% of GPT-2's *exact* perplexity across standard benchmarks, and beats it outright on some (e.g. PTB) — the first time a non-autoregressive model has seriously challenged autoregression on likelihood at this scale.

## A subtlety: forward KL and leakage

Perplexity/MLE training minimises **forward KL** $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ — mode-covering, penalising the model for missing real data but lenient about occasionally emitting low-probability junk ("leakage"). Sample quality is closer to a **reverse-KL** question — see [[kl-divergence-and-mle]] for the general forward/reverse asymmetry. Good perplexity certifies the model doesn't miss data; it doesn't certify the model never produces garbage. That two independently-measured axes (perplexity here, generation quality in [[discrete-diffusion-sampling]]) both come out strong is the real achievement of SEDD.

Related: [[concrete-score]], [[discrete-diffusion-sampling]], [[elbo]], [[vae-autoencoder-perspective]], [[kl-divergence-and-mle]], [[density-estimation-evaluation]], [[sedd]].
