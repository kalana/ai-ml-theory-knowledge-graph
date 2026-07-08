---
type: lecture
status: to-read
tags: [cs236, gans, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[5.1.1-Two-Sample-Tests-via-a-Discriminator-notes]]", "[[5.1.2-Generative-Adversarial-Networks-notes]]", "[[5.2.1-Training-with-f-Divergences-notes]]", "[[5.2.2-f-GAN-Towards-Variational-Divergence-Minimization-notes]]", "[[5.2.3-Wasserstein-GAN-WGAN-notes]]", "[[5.2.4-BiGAN-Inferring-Latent-Representations-notes]]"]
---

# CS236 Lecture 5 — Generative Adversarial Networks

Covers Module 5: the likelihood-free pivot motivated by `cs236-lecture-04`'s closing recap ([[likelihood-vs-sample-quality]]). **5.1** builds the discriminator-as-two-sample-test and the resulting GAN minimax game. **5.2** generalises to the full f-divergence family, then steps outside it (Wasserstein), then adds back the missing inference direction (BiGAN).

## 5.1.1 — Two-Sample Tests via a Discriminator

Hand-picked statistics (sample means, variances) are foolable in high dimensions — [[two-sample-tests|learn the statistic instead]]: train a classifier to separate real from fake, use its confusion as the similarity measure. Derives the optimal discriminator $D^*=p_{\text{data}}/(p_{\text{data}}+p_\theta)$, which collapses to $\tfrac12$ everywhere exactly when the model matches the data.

## 5.1.2 — Generative Adversarial Networks (GANs)

Closes the loop: also train the generator to confuse the discriminator, giving the minimax game $\min_\theta\max_\phi V$. Substituting the optimal discriminator reveals the generator is secretly minimising the [[generative-adversarial-networks|Jensen–Shannon divergence]] — same global optimum as maximum likelihood, very different practical behaviour (mode-seeking, unstable, no clean stopping rule).

## 5.2.1 — Training with f-Divergences

Was JSD special, or just one setting of a dial? [[f-divergences|The f-divergence template]] $D_f(p\|q)=\mathbb E_q[f(p/q)]$ generates KL, reverse-KL, JSD, total variation, and Hellinger from one convex function $f$ — but every choice hides an uncomputable density ratio involving $p_{\text{data}}$.

## 5.2.2 — f-GAN: Towards Variational Divergence Minimization

The **Fenchel conjugate** breaks the wall: any convex $f$ equals the envelope of its tangent lines, which pulls the density ratio outside $f$ into a linear position, cancelling the unknown densities into a sample-only lower bound. The [[f-gan|f-GAN]] trains a critic and generator against *any* chosen f-divergence — JSD recovers the vanilla GAN exactly.

## 5.2.3 — Wasserstein GAN (WGAN)

Every f-divergence goes flat (zero gradient) on disjoint support — the normal state early in GAN training. The [[wasserstein-gan|Wasserstein/Earth-Mover distance]] instead measures transport cost, varying smoothly with the gap; Kantorovich–Rubinstein duality rewrites it as a max over 1-Lipschitz critics. No formal bound (unlike f-GAN), but far more stable in practice, especially with the gradient-penalty variant (WGAN-GP).

## 5.2.4 — BiGAN: Inferring Latent Representations

A GAN generates beautifully but has no $x\to z$ direction — the generator is deliberately non-invertible and the objective never touches $z$ on the data side. [[bigan|BiGAN]] adds an encoder and makes the discriminator judge whole $(x,z)$ pairs; fooling it forces the encoder to invert the generator, giving VAE-style features trained purely adversarially.

## Where this leads

Module 5 completes the "restrict a witness function, get a divergence" story: cross-entropy/sigmoid → JSD, $f^*$ penalty → any f-divergence, 1-Lipschitz → Wasserstein. Architectural/task variants (conditional GANs, CycleGAN's cycle-consistency, progressive growing) all keep this adversarial core. The course's honest verdict: GANs have been largely overtaken by diffusion models, which offer a single stable loss with a clean stopping criterion — but the adversarial idea persists as a sharpening tool bolted onto other generative models.
