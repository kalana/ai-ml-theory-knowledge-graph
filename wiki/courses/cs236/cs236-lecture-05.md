---
type: lecture
status: to-read
tags: [cs236, gans, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[5.1.1-Two-Sample-Tests-via-a-Discriminator-notes]]", "[[5.1.2-Generative-Adversarial-Networks-notes]]", "[[5.2.1-Training-with-f-Divergences-notes]]", "[[5.2.2-f-GAN-Towards-Variational-Divergence-Minimization-notes]]", "[[5.2.3-Wasserstein-GAN-WGAN-notes]]", "[[5.2.4-BiGAN-Inferring-Latent-Representations-notes]]"]
---

# CS236 Lecture 5 — Generative Adversarial Networks

Covers Module 5: the likelihood-free pivot motivated by `cs236-lecture-04`'s closing recap ([[likelihood-vs-sample-quality]]). **5.1** builds the discriminator-as-two-sample-test and the resulting GAN minimax game. **5.2** generalises to the full f-divergence family, then steps outside it (Wasserstein), then adds back the missing inference direction (BiGAN).

The premise: stop scoring probabilities entirely — just ask *"can anyone tell the model's samples apart from real data?"* If no test can, the model is as good as right.

## 5.1.1 — Two-Sample Tests via a Discriminator

A two-sample test asks whether two bags of samples came from the same distribution. Hand-picked statistics (compare the sample means, the variances...) are foolable in high dimensions — a fake-image distribution can match any fixed handful of summary numbers while being wrong everywhere else. So [[two-sample-tests|learn the statistic instead]]: train a classifier (the **discriminator**) to separate real from fake, and use *how confused it is* as the similarity measure — if even a trained expert can't beat coin-flipping, the fakes are good. Derives the optimal discriminator $D^*=p_{\text{data}}/(p_{\text{data}}+p_\theta)$ — just "what fraction of the things that look like $x$ are real?" — which collapses to $\tfrac12$ everywhere exactly when the model matches the data.

## 5.1.2 — Generative Adversarial Networks (GANs)

Closes the loop: also train the generator to *confuse* the discriminator, giving the minimax game $\min_\theta\max_\phi V$ — counterfeiter vs. detective, each improving in response to the other. Substituting the optimal discriminator into the game reveals the generator is secretly minimising the [[generative-adversarial-networks|Jensen–Shannon divergence]] between data and model — so the game has the right global optimum (same as maximum likelihood: $p_\theta = p_{\text{data}}$) but very different practical behaviour: mode-seeking (happy to produce a few things well and ignore the rest — sharp but incomplete, the reverse-KL temperament from [[kl-divergence-and-mle]]), unstable (two networks chasing each other rather than one descending a fixed loss), and no clean stopping rule (the loss value doesn't tell you how good the samples are).

## 5.2.1 — Training with f-Divergences

Was JSD special, or just one setting of a dial? [[f-divergences|The f-divergence template]] $D_f(p\|q)=\mathbb E_q[f(p/q)]$ — "average, under the model, some convex penalty $f$ of the reality-to-model ratio" — generates KL, reverse-KL, JSD, total variation, and Hellinger just by choosing $f$: one recipe, many yardsticks, each punishing over- vs under-assignment differently. But every choice hides the same showstopper: the density ratio $p_{\text{data}}/p_\theta$ contains the *unknowable* data density.

## 5.2.2 — f-GAN: Towards Variational Divergence Minimization

The **Fenchel conjugate** breaks the wall. Geometric idea: any convex curve is exactly the upper envelope of all its tangent lines, so $f(u)$ can be rewritten as a *maximisation over lines* $\sup_t\,[t\cdot u - f^*(t)]$. The payoff of that rewrite: the troublesome ratio $u = p/q$ now appears **linearly** (not inside $f$), and a linear-in-ratio expectation cancels: $\mathbb E_q[t(x)\,p(x)/q(x)] = \mathbb E_p[t(x)]$ — the unknown densities vanish into "average over real samples" and "average over fake samples," both available. The [[f-gan|f-GAN]] trains a critic (playing the tangent-line variable $t$, pushing the bound tight) and a generator (minimising the bound) against *any* chosen f-divergence — choosing JSD recovers the vanilla GAN exactly.

## 5.2.3 — Wasserstein GAN (WGAN)

Every f-divergence shares a blind spot: if model and data occupy **disjoint regions** (no overlap — the normal state early in training, when fakes are obviously fake), the divergence saturates at its maximum and its gradient is zero: "completely wrong" reads the same whether you're close or far, so the generator gets no direction to improve. The [[wasserstein-gan|Wasserstein/Earth-Mover distance]] fixes this by measuring *transport cost* — think of each distribution as a pile of earth; the distance is the minimum total effort (mass × distance) to reshape one pile into the other — which decreases smoothly as the fake pile moves toward the real one, gradient signal intact even with zero overlap. Kantorovich–Rubinstein duality turns this transport problem into a trainable form: a max over **1-Lipschitz** critics (functions whose output can't change faster than the input — a bounded-slope rule that stops the critic scoring "real +∞ / fake −∞" trivially). No formal bound (unlike f-GAN), but far more stable in practice, especially with the gradient-penalty variant (WGAN-GP).

## 5.2.4 — BiGAN: Inferring Latent Representations

A GAN generates beautifully but has no $x\to z$ direction — you can't ask "what code would produce this image?": the generator is deliberately non-invertible and the objective never touches $z$ on the data side. [[bigan|BiGAN]] adds an encoder and makes the discriminator judge whole **pairs** $(x,z)$ — (real image, encoded code) vs (generated image, the noise that made it). The only way to fool a pair-judging discriminator is for the two joint distributions to match, which forces encoder and generator to become mutual inverses — VAE-style features, trained purely adversarially, no reconstruction loss anywhere.

## Where this leads

Module 5 completes the "restrict a witness function, get a divergence" story: constrain the critic one way and each constraint *is* a divergence — cross-entropy/sigmoid → JSD, $f^*$ penalty → any f-divergence, 1-Lipschitz → Wasserstein. Architectural/task variants (conditional GANs, CycleGAN's cycle-consistency, progressive growing) all keep this adversarial core. The course's honest verdict: GANs have been largely overtaken by diffusion models, which offer a single stable loss with a clean stopping criterion — but the adversarial idea persists as a sharpening tool bolted onto other generative models. The same two-sample-test machinery returns in Module 8 as an *evaluation* tool (KID), and the real-vs-noise classification idea returns as [[noise-contrastive-estimation]] for EBMs.
