---
type: concept
flagged-updated: true
tags: [cs236, normalizing-flows, probability, foundations]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[4.1.1-Invertible-Transformations-notes]]"]
---

# Change of Variables

The calculus identity that makes [[normalizing-flows|flow models]] work: what happens to a probability density when a random variable is pushed through an invertible function ([[4.1.1-Invertible-Transformations-notes]]).

## The core intuition

A transformation that locally **stretches** space by some factor must **shrink** the density there by the same factor, so total probability stays $1$. Stretch a uniform slab of probability mass to $4\times$ its width and its height must drop to $1/4$ — the mass is fixed, only its spread changes.

## 1D formula

For $X = f(Z)$ with $f$ differentiable and monotone, inverse $h = f^{-1}$:

$$p_X(x) = p_Z(h(x))\,|h'(x)| = \frac{p_Z(z)}{|f'(z)|}, \quad z = f^{-1}(x)$$

Invert to find the unique $z$ that produced $x$, evaluate the original density there, then rescale by the local stretch factor of the inverse map. (The naive mistake: treating a density like a probability that can be plugged in directly, forgetting the rescaling — e.g. $X=4Z$ for $Z\sim\mathcal U[0,2]$ gives $X\sim\mathcal U[0,8]$, not a density that just inherits $p_Z$'s value.)

## Linear maps in $\mathbb R^n$

For $\mathbf X = A\mathbf Z$, $A$ square invertible, $W=A^{-1}$:

$$p_{\mathbf X}(\mathbf x) = p_{\mathbf Z}(W\mathbf x)\,|\det W| = \frac{p_{\mathbf Z}(W\mathbf x)}{|\det A|}$$

$|\det A|$ is the volume of the parallelotope the unit hypercube maps to — the direct multivariate analogue of $|f'|$. Dividing by it is what keeps the transformed density normalised to $1$; this renormalisation is the origin of the term **normalizing** flow.

## General nonlinear maps

Replace the constant linear map with the **[[math-jacobian|Jacobian]]** $J_f(\mathbf z)$ (the best local linear approximation, i.e. first-order Taylor expansion; its determinant is the local volume-change factor):

$$p_{\mathbf X}(\mathbf x) = p_{\mathbf Z}(f^{-1}(\mathbf x))\left|\det J_{f^{-1}}(\mathbf x)\right| = \frac{p_{\mathbf Z}(\mathbf z)}{|\det J_f(\mathbf z)|}, \quad \mathbf z = f^{-1}(\mathbf x)$$

The three forms nest: scalar $\subset$ linear-$n$D $\subset$ nonlinear-$n$D, each recovering the previous as a special case.

## Why this matters for generative modelling

Because the map is invertible, every $x$ has exactly *one* corresponding $z$ — there is nothing to marginalise or sum over. This is precisely what [[variational-autoencoders|VAEs]] lack: their marginal $p_\theta(x)=\int p(z)p_\theta(x\mid z)\,dz$ requires integrating over every $z$ that *could* have produced $x$. A flow sidesteps that integral entirely by requiring invertibility — see [[normalizing-flows]] for the resulting model.

## Constraints and edge cases

Requires $\dim(z)=\dim(x)$ (an invertible map can't change dimension) — flows trade compression for tractable likelihoods. Requires continuous data (the formula lives on derivatives); discrete data (text, pixel categories) has no differentiable invertible analogue, so flows don't apply without dequantisation tricks. The absolute value on the determinant exists because density can't be negative — orientation-reversing maps would otherwise produce a negative value; only the *size* of the volume change matters.

Related: [[math-jacobian]], [[normalizing-flows]], [[variational-autoencoders]], [[latent-variable-models]].
