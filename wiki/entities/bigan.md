---
type: entity
flagged-updated: true
tags: [cs236, gans, generative-models, representation-learning]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[5.2.4-BiGAN-Inferring-Latent-Representations-notes]]"]
---

# BiGAN (Bidirectional GAN)

Adds the missing $x\to z$ inference direction that a plain [[generative-adversarial-networks|GAN]] lacks by construction — the generator is deliberately non-invertible (unlike a [[normalizing-flows|flow]]), and the standard objective never looks at $z$ on the data side (unlike a [[variational-autoencoders|VAE]]'s trained encoder) ([[5.2.4-BiGAN-Inferring-Latent-Representations-notes]]).

## The construction: match joints, not just marginals

Add an encoder $E_\psi: x\to z$, and consider two ways of producing an $(x,z)$ pair:

- **Generator's joint** $p_G$: $z\sim p(z)$, pair $(G_\theta(z), z)$ — the code is *known* because it was drawn first.
- **Encoder's joint** $p_E$: $x\sim p_{\text{data}}$, pair $(x, E_\psi(x))$ — the code is *inferred*.

A discriminator $D_\phi(x,z)$ judges whole **pairs**, not just images:

$$\min_{\theta,\psi}\max_\phi \Big(\mathbb E_{x\sim p_{\text{data}}}[\log D_\phi(x,E_\psi(x))] + \mathbb E_{z\sim p(z)}[\log(1-D_\phi(G_\theta(z),z))]\Big)$$

Generator and encoder are now *teammates*, jointly minimising against the discriminator.

## Why fooling the discriminator forces $E = G^{-1}$

At the ideal equilibrium $p_G(x,z) = p_E(x,z)$ — matching the **coupling**, not just the $x$-marginal. On the generator side $z$ is literally the code that produced $x$; for the encoder's joint to match exactly, $E_\psi(x)$ must recover that same code, i.e. $E_\psi \approx G_\theta^{-1}$. If the discriminator only compared $x$-marginals, $E$ would be completely unconstrained — judging pairs is what pins the encoder down.

## Contrast with the VAE encoder

Same goal as a VAE — "encoder output should be indistinguishable from a real latent" — but enforced adversarially (a discriminator judging pairs) instead of by a [[kl-divergence-and-mle|KL]] term in the [[elbo|ELBO]]. The BiGAN encoder is also typically **deterministic** ($z=E(x)$), not a distribution like the VAE's $q_\phi(z\mid x)$.

## Uses and limits

At test time: sample-and-decode with $G_\theta$ to generate; run $E_\psi$ on a real $x$ to extract features (clustering, transfer learning, semi-supervised learning). A cheaper (but indirect) alternative is reusing the plain GAN discriminator's late-layer activations as features. Only the idealised optimum guarantees exact inversion; in practice reconstructions $G_\theta(E_\psi(x))$ are approximate and BiGAN inherits ordinary GAN training instability.

## Where this leads

The lecture flags **cycle consistency** ($G(E(x))\approx x$ and vice versa) as a stronger constraint than joint-matching alone — the engine behind CycleGAN's unpaired image-to-image translation.

Related: [[generative-adversarial-networks]], [[variational-autoencoders]], [[vae-autoencoder-perspective]], [[two-sample-tests]].
