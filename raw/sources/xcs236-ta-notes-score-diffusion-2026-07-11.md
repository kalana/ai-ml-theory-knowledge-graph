---
type: source
status: to-read
tags: [cs236, score-matching, diffusion, practical, ta-notes]
created: 2026-07-11
updated: 2026-07-11
sources: []
---

# XCS236 TA study notes — Score & Diffusion (practical)

TA-authored study guide (XCS236 Deep Generative Models, Q2 2026) covering the practical/implementation side of score-based and diffusion models. Provided as exam/assignment preparation. Ingested for its net-new practical content only; the score-matching and diffusion theory already lives in the vault.

Net-new material extracted into the graph:

- [[diffusion-inpainting]] — using a trained diffusion model to fill a masked region by re-imposing the (noised) known pixels at every reverse step (new concept page).
- [[efficient-diffusion-sampling]] — added the **η (eta) continuum**: DDPM (stochastic) and DDIM (deterministic) are the two ends of a single noise-injection dial, not rival algorithms.

Everything else (score = arrow field that ignores the normaliser $Z$; ESM/SSM/DSM estimators; trace-of-Jacobian = divergence; Hutchinson's estimator; Vincent's identity that denoising = score matching; the closed-form forward marginal and $\bar\alpha_t$ signal-survival bookkeeping; concrete score for discrete data) was already covered and not duplicated.
