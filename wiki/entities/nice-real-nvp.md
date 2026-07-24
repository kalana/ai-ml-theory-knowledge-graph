---
type: entity
flagged-updated: true
tags: [cs236, normalizing-flows, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[4.1.3-NICE-and-Real-NVP-notes]]"]
---

# NICE and Real-NVP

The **coupling layer** — the concrete invertible-with-cheap-[[math-jacobian|Jacobian]] layer that [[normalizing-flows]] needs ([[4.1.3-NICE-and-Real-NVP-notes]]). Split $\mathbf z$ into a frozen block $\mathbf z_{1:d}$ and a transformed block $\mathbf z_{d+1:n}$; pass the first through unchanged, use it to condition an arbitrary neural network that reshapes the second.

## NICE — additive coupling

$$\mathbf x_{1:d} = \mathbf z_{1:d}, \qquad \mathbf x_{d+1:n} = \mathbf z_{d+1:n} + m_\theta(\mathbf z_{1:d})$$

Inversion never requires inverting $m_\theta$: read the frozen block straight off the output, recompute the shift, subtract it. The Jacobian is block lower-triangular with identity blocks on the diagonal, so $\det J = 1$ — **volume-preserving**. A final per-dimension rescaling layer ($x_i=s_iz_i$, $\det J=\prod_i s_i$) is added on top to let the model set overall per-axis scale, since additive coupling alone can never do so.

## Real-NVP — affine coupling

Adds a learned scale on top of the shift, via two networks $\mu_\theta,\alpha_\theta$ reading the frozen block:

$$\mathbf x_{d+1:n} = \mathbf z_{d+1:n}\odot\exp(\alpha_\theta(\mathbf z_{1:d})) + \mu_\theta(\mathbf z_{1:d})$$

$\exp$ guarantees the scale stays strictly positive (hence invertible) for any real-valued network output. The Jacobian's transformed block is now diagonal with entries $\exp(\alpha_i)$, so $\det J = \exp(\sum_i \alpha_i)$ — **non-volume-preserving**, strictly more expressive than NICE (which is the special case $\alpha\equiv 0$).

## Why it works — the block-triangular determinant

$\det\begin{pmatrix}I_d & 0\\ B & D\end{pmatrix} = \det(D)$ — the off-diagonal block $B$ (all the network's messy derivatives) never enters the determinant regardless of how complex the network is. Only the diagonal block $D$ matters, and coupling layers engineer $D$ to be identity (NICE) or diagonal-with-scales (Real-NVP).

## Practical notes

The split isn't required to be 50/50; what matters is **permuting which coordinates are frozen between layers** so every coordinate eventually gets transformed. Latent-space interpolation between real images (invert to $z$, interpolate on the Gaussian sphere, decode) produces smooth blends — evidence the flow's non-compressive latent still carries meaningful geometry.

Related: [[normalizing-flows]], [[change-of-variables]], [[maf-iaf]].
