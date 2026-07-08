---
type: concept
flagged-updated: true
tags: [cs236, evaluation, variational-autoencoders, representation-learning]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[8.1.3-Evaluating-Latent-Representations-and-Prompting-notes]]"]
---

# Evaluating Latent Representations

The third evaluation goal ([[8.1.3-Evaluating-Latent-Representations-and-Prompting-notes]]): often the point of training a generative model on unlabelled data isn't the samples or the density but the **latent code** $z$ itself — is it a useful representation? Without a downstream task, "good representation" has no single definition, so the field measures specific *aspects*, which can disagree with each other.

## Clustering quality — homogeneity, completeness, V-measure

Cluster the latent codes (e.g. k-means) and check against held-out labels. **Homogeneity** $h = 1 - H(C\mid K)/H(C)$ asks "is each cluster pure (one class)?" **Completeness** $c = 1 - H(K\mid C)/H(K)$ asks "is each class kept in one cluster?" They trade off (singleton clusters: $h{=}1$, $c{\approx}0$; one big cluster: $c{=}1$, $h{=}0$), so the **V-measure** $V = 2hc/(h+c)$ (harmonic mean, like F1) is the reported single number.

## Reconstruction fidelity — the lossy-compression view

Encode $x\to z\to\hat x$ and measure the gap: MSE, or the perceptual cousins PSNR (log-scaled MSE) and SSIM (structure-weighted). The real trade-off is fidelity vs. code size — learned representations can hit ~90× compression at quality comparable to JPEG's ~17×, because the model learned data-specific structure rather than generic pixel statistics. Caveat: a model trained *with* a reconstruction loss (VAE) is unfairly advantaged on this metric versus one without (GAN) — match the metric to the intended use.

## Disentanglement — and its impossibility

The dream: each latent coordinate controls one independent, human-meaningful factor (nonlinear PCA that finds true generative factors, not just orthogonal variance axes). Measured via e.g. linear-probe accuracy predicting a known factor from a single coordinate. **Locatello et al. (2019, ICML best paper): unsupervised disentanglement from unlabelled data alone is provably impossible** — any disentangled solution can be reparametrised into an equally-likely entangled one indistinguishable by the data. Empirical successes smuggle in inductive biases or weak supervision; they work but aren't theoretically guaranteed.

## The throughline

Reconstruction, clustering, and disentanglement can rank models in opposite orders — there is no universal "best representation," only "best for what you'll do with it."

Related: [[density-estimation-evaluation]], [[sample-quality-metrics]], [[prompting]], [[variational-autoencoders]].
