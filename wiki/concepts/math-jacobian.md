---
type: concept
flagged-updated: true
tags: [foundations, mathematics, calculus, linear-algebra, normalizing-flows]
created: 2026-07-12
updated: 2026-07-12
sources: []
---

# Jacobian (Matrix & Determinant)

The **Jacobian** is the multivariable generalisation of the derivative: for a vector-valued function it collects *all* the first-order partial derivatives into one matrix, and that matrix is the **best local linear approximation** of the function at a point. Its **determinant** measures the local **volume-change factor** of the map. This single object is the engine behind [[change-of-variables|change of variables]] and therefore the central computational bottleneck of [[normalizing-flows|normalizing flow models]]. (Written from first principles — no assumed memory of multivariable calculus; every symbol has a spoken form in [[math-symbols-reference]]. **Not to be confused** with the similarly named *Jacobi iterative method*, an unrelated linear-system solver — see the disambiguation at the bottom.)

## Definition

Take a function $f:\mathbb R^n\to\mathbb R^m$ mapping an $n$-vector $\mathbf x=(x_1,\dots,x_n)$ to an $m$-vector $\mathbf y=(y_1,\dots,y_m)$, with each output written explicitly as $y_i=f_i(x_1,\dots,x_n)$. The **Jacobian matrix** stacks every partial derivative:

$$J_f(\mathbf x)=\frac{\partial f}{\partial \mathbf x}=\begin{bmatrix}\dfrac{\partial y_1}{\partial x_1} & \cdots & \dfrac{\partial y_1}{\partial x_n}\\[1ex]\vdots & \ddots & \vdots\\[1ex]\dfrac{\partial y_m}{\partial x_1} & \cdots & \dfrac{\partial y_m}{\partial x_n}\end{bmatrix}, \qquad [J_f]_{ij}=\frac{\partial f_i}{\partial x_j}.$$

Plain reading: entry $(i,j)$ answers "if I nudge input $j$ a little, how much does output $i$ move?" Row $i$ is the gradient of the $i$-th output; column $j$ collects every output's sensitivity to input $j$. (Definition per Wolfram MathWorld; Simon & Blume 1994, Kaplan 1984.)

The **Jacobian determinant** is defined only when the matrix is square ($m=n$) and is written

$$\det J_f = \left|\frac{\partial(y_1,\dots,y_n)}{\partial(x_1,\dots,x_n)}\right|.$$

Confusingly, "**the Jacobian**" is used in the literature for *both* the matrix and this determinant — context decides which. In this vault, "Jacobian matrix" or $J_f$ = the matrix; "Jacobian determinant" or $\det J_f$ = the scalar.

## Intuition 1 — the best local linear map

A smooth function can be curvy globally, but **zoom in far enough at any point and it looks flat** — like a straight line for $f:\mathbb R\to\mathbb R$, like a flat plane/linear map for higher dimensions. The Jacobian *is* that local linear map. This is the multivariable version of the defining fact of the ordinary derivative (see [[math-notation-and-foundations#Derivatives as local linear approximation|derivatives as local linear approximation]]):

$$f(\mathbf x+\mathbf h)\;\approx\; f(\mathbf x)+J_f(\mathbf x)\,\mathbf h\qquad(\text{for small }\mathbf h).$$

Plain reading: near a point $\mathbf x$, the change in output is approximately the Jacobian times the input nudge — exactly the scalar rule $f(x+h)\approx f(x)+f'(x)h$ with the single slope $f'(x)$ replaced by the whole matrix $J_f$. So the Jacobian is "the slope, but in every input–output direction at once."

## Intuition 2 — the determinant is a local volume-change factor

Because $J_f$ is a linear map, its determinant carries the same meaning determinants always do (see [[math-linear-algebra-foundations#Determinant and inverse (2×2)|linear algebra foundations]]): **the factor by which the map scales area / volume**. Picture a grid of tiny unit squares laid over the input space. Apply $f$: each square warps into a small parallelogram. $|\det J_f|$ is the **area of that warped parallelogram per unit area of the original square** — the local stretch/shrink of space. Formally, MathWorld's change-of-variables reading:

$$dy_1\cdots dy_n = \left|\frac{\partial(y_1,\dots,y_n)}{\partial(x_1,\dots,x_n)}\right|\,dx_1\cdots dx_n.$$

The sign and size split cleanly:

- $|\det J_f|>1$ → the map **expands** volume near that point.
- $|\det J_f|<1$ → it **compresses** volume.
- $|\det J_f|=1$ → **volume-preserving** (areas unchanged; e.g. a rotation).
- $\det J_f<0$ → orientation **flips** (a mirror reflection); only the absolute value matters when rescaling densities, because volume can't be negative.
- $\det J_f=0$ → the map squashes space flat in some direction and is **not locally invertible** there (no inverse — the same degeneracy as a zero determinant in linear algebra).

## How it correlates to the rest of the vault

**Change of variables ([[change-of-variables]]).** When a random variable is pushed through an invertible map, densities must be rescaled by exactly the local volume-change factor to keep total probability $=1$. The Jacobian determinant *is* that factor:

$$p_X(\mathbf x)=p_Z\!\big(f^{-1}(\mathbf x)\big)\,\left|\det J_{f^{-1}}(\mathbf x)\right|=\frac{p_Z(\mathbf z)}{\left|\det J_f(\mathbf z)\right|},\quad \mathbf z=f^{-1}(\mathbf x).$$

Plain reading: if $f$ stretches a region of $z$-space to $3\times$ its volume, the same probability mass spreads over $3\times$ the area, so the density there must drop to $1/3$ — which is exactly what dividing by $|\det J_f|$ does. It appears here precisely because of the volume-ratio identity above (this is the "change of variables theorem" MathWorld points to).

**Normalizing flows ([[normalizing-flows]]).** This is where the Jacobian is the *central object*. A flow's exact log-likelihood is $\log p_Z(\mathbf z)+\log|\det J_{f^{-1}}|$. The catch: a general $n\times n$ determinant costs $O(n^3)$ — hopeless inside a training loop over image-sized $n$. So every flow architecture is engineered to make the Jacobian **triangular**, whose determinant is just the product of the diagonal, $O(n)$:

- **Coupling layers** ([[nice-real-nvp|NICE / RealNVP]]) split $\mathbf z$ into a frozen block and a transformed block, giving a block-triangular Jacobian by construction ($\det J=1$ for additive coupling; $\det J=\exp(\sum_i\alpha_i)$ for affine).
- **Autoregressive flows** ([[maf-iaf|MAF / IAF]], MintNet) make output $i$ depend only on inputs $\le i$, forcing a lower-triangular Jacobian with $\log|\det J|=\sum_i\alpha_i$.

**Composition.** Because flows chain many layers and $\det(AB)=\det(A)\det(B)$, the total log-determinant is a **sum** of per-layer log-determinants — which is why a flow reports log-likelihood as a sum of cheap terms rather than one giant matrix computation.

**Score-based / diffusion models ([[score-function]], [[score-based-sde]], [[diffusion-probability-flow-ode]]).** The score $\nabla_x\log p(x)$ is a *gradient* (a vector), not a Jacobian — but it is Jacobian-adjacent: the **Jacobian of the score/drift field** shows up in continuous-time change of variables. In the probability-flow ODE / Neural-ODE ("instantaneous change of variables", à la FFJORD) the log-density evolves by the **trace of the Jacobian** of the drift, $\frac{d\log p}{dt}=-\operatorname{tr}(J)$ — the continuous-time analogue of $\log|\det J|$ (the divergence of the field). Contrast [[variational-autoencoders|VAEs]], which need no Jacobian at all: they sidestep exact change-of-variables via the [[elbo|ELBO]], since encoder/decoder need not be invertible.

**Linear-algebra grounding.** For a purely linear map $\mathbf y=A\mathbf x$ the Jacobian is just $A$ itself (constant everywhere), and $\det J=\det A$ — recovering the ordinary determinant-as-volume-scale of [[math-linear-algebra-foundations]]. The Jacobian is what lets that constant-linear picture apply *locally* to nonlinear maps.

**Related matrices.** The **Hessian** is the Jacobian of the gradient (second derivatives, curvature); the **implicit function theorem** and **curvilinear coordinate** changes both hinge on a non-zero Jacobian determinant (Wolfram MathWorld "See also").

## Worked example — polar coordinates

The classic small example. Map $(r,\theta)\mapsto(x,y)$ with $x=r\cos\theta$, $y=r\sin\theta$:

$$J=\begin{bmatrix}\partial x/\partial r & \partial x/\partial\theta\\ \partial y/\partial r & \partial y/\partial\theta\end{bmatrix}=\begin{bmatrix}\cos\theta & -r\sin\theta\\ \sin\theta & r\cos\theta\end{bmatrix},\qquad \det J = r(\cos^2\theta+\sin^2\theta)=r.$$

Plain reading: $\det J=r$ is why the area element in polar coordinates is $dx\,dy=r\,dr\,d\theta$ — a patch far from the origin (large $r$) covers more area per unit $(dr,d\theta)$ than one near it. This is the volume-change factor in action.

## Disambiguation — Jacobian vs Jacobi method

The name "Jacobi/Jacobian" attaches to two unrelated objects (both after Carl Gustav Jacob Jacobi):

- **This page — the Jacobian matrix/determinant**: a matrix of *partial derivatives*, a calculus object about how a nonlinear map stretches space. Central to flows and change of variables.
- **The Jacobi iterative method** (sometimes loosely called "the Jacobian method"): a *numerical linear algebra* algorithm for solving a linear system $A\mathbf x=\mathbf b$ by repeated approximation (split $A=D+R$, iterate $\mathbf x^{(k+1)}=D^{-1}(\mathbf b-R\mathbf x^{(k)})$). It involves no derivatives, is unrelated to deep generative modelling, and does **not** appear in CS236 — the shared name (both after C. G. J. Jacobi) is a coincidence of eponymy, and conflating them is a common error. It has no page in this vault by design; this note exists only to keep the two straight.

Related: [[change-of-variables]], [[normalizing-flows]], [[nice-real-nvp]], [[maf-iaf]], [[score-function]], [[score-based-sde]], [[diffusion-probability-flow-ode]], [[math-linear-algebra-foundations]], [[math-notation-and-foundations]].
