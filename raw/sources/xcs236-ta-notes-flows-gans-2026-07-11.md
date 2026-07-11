---
type: source
status: to-read
tags: [cs236, normalizing-flows, gans, practical, ta-notes]
created: 2026-07-11
updated: 2026-07-11
sources: []
---

# XCS236 TA study notes — Flows & GANs (practical)

TA-authored study guide (XCS236 Deep Generative Models, Q2 2026) covering the practical/implementation side of normalizing flows and GANs. Provided as exam/assignment preparation. Ingested for its net-new practical content only; the underlying theory already lives in the vault, so this source contributes a small number of additions rather than new full pages.

Net-new material extracted into the graph:

- [[projection-discriminator]] — the theoretically-optimal way a conditional GAN's discriminator should use the class label (new concept page).
- [[generative-adversarial-networks]] — clarified that vanilla GANs suffer **two distinct** vanishing-gradient problems (loss saturation vs. the JS-constant on disjoint support), and only the first is fixed by the non-saturating loss.

Everything else in the guide (change-of-variables/Jacobian, MAF's slow-forward/fast-inverse asymmetry, minimax→non-saturating loss, JSD, Wasserstein distance, weight-clipping vs. gradient-penalty at interpolated points) was already covered by existing pages and deliberately not duplicated.
