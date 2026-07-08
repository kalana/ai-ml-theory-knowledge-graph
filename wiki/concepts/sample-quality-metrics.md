---
type: concept
flagged-updated: true
tags: [cs236, evaluation, gans, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[8.1.2-Sample-Quality-notes]]"]
---

# Sample-Quality Metrics: IS, FID, KID

When [[density-estimation-evaluation|likelihood]] is unavailable (GANs) or beside the point (you want pretty images), score models by **sample quality** instead ([[8.1.2-Sample-Quality-notes]]). Gold standard: ask humans (e.g. **HYPE** — the minimum image-exposure time at which people can still tell real from fake) — but expensive, hard to reproduce, and blind to memorisation (a model that replays training data passes flawlessly). The field's workaround: borrow a pre-trained classifier (InceptionNet) as a perception proxy. Why not compare raw pixels? Two photos of the same dog can differ in every single pixel; the classifier's hidden-layer *features* encode semantics ("floppy ears, fur"), so distances in feature space track meaning rather than lighting.

## Inception Score (IS)

Combines two things via the classifier's predictive distribution $p(y\mid x)$: **sharpness** (each generated image should be confidently classified — low per-image entropy $H(p(y\mid x))$) and **diversity** (the *marginal* label distribution $c(y)=\mathbb E_{x}[p(y\mid x)]$ across the batch should be spread over many classes — high $H(c)$). Bundled as

$$\mathrm{IS} = \exp\!\big(\mathbb E_x[\mathrm{KL}(p(y\mid x)\,\|\,c(y))]\big),$$

equivalently $\exp(H(c) - \mathbb E_x[H(p(y\mid x))])$. **Higher is better.** Blind spot: IS never looks at real data — a generator producing every ImageNet class but only one image *per* class (mode-dropped within class) still scores well.

## Fréchet Inception Distance (FID)

Fixes IS's blindness by actually comparing fake features to real features. Embed a large batch of real and fake images as two point-clouds in feature space, summarise each cloud by its centre and spread (fit a Gaussian: $(\mu_r,\Sigma_r)$, $(\mu_g,\Sigma_g)$), and measure how far apart the two summaries are — the squared Wasserstein-2 distance between the Gaussians (closed form):

$$\mathrm{FID} = \|\mu_r-\mu_g\|^2 + \mathrm{Tr}\big(\Sigma_r+\Sigma_g-2(\Sigma_r\Sigma_g)^{1/2}\big).$$

**Lower is better** (0 = statistically indistinguishable feature clouds). The Gaussian-fit is a convenience, not a principled assumption about real feature distributions — never optimise a model *against* FID directly (Goodhart's law).

## Kernel Inception Distance (KID)

FID's more principled cousin: runs an actual two-sample test (**Maximum Mean Discrepancy**, same machinery as GAN two-sample-test discriminators) on the feature clouds instead of forcing a Gaussian fit — $\mathrm{MMD}^2 = \mathbb E[k(r,r')] + \mathbb E[k(g,g')] - 2\mathbb E[k(r,g)]$, zero iff the distributions match. Unbiased and assumption-free, but $O(n^2)$ vs FID's $O(n)$.

## Practical guidance

None of IS/FID/KID detects memorisation (a copied training set scores perfectly on all of them). For modern text-to-image systems, no single number suffices — the **HEIM** benchmark (Stanford) bundles image quality with caption alignment, bias, toxicity, and robustness across many scenarios.

Related: [[density-estimation-evaluation]], [[representation-evaluation]].
