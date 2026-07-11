---
type: concept
flagged-updated: true
tags: [foundations, mathematics, notation, reference, pronunciation]
created: 2026-07-11
updated: 2026-07-11
sources: ["[[mml-table-of-symbols-2026-07-11]]"]
---

# Math Symbols & Notation Reference

The vault's **lookup index** for mathematical notation: every recurring symbol with *how to read it aloud* and what it means. Built from the *Mathematics for Machine Learning* Table of Symbols ([[mml-table-of-symbols-2026-07-11]]), enriched with pronunciations (Kalana learned this maths in Sinhala; the "Read it as" column is the English spoken form). For worked *explanations* rather than lookups, see the theory pages [[math-notation-and-foundations]] and [[math-linear-algebra-foundations]].

Greek letters have more than one accepted English pronunciation — the "Read it as" column gives the common lecture-hall version. Stress is written in CAPS (e.g. "THAY-ta").

## Scalars, vectors, matrices & basic objects

| Symbol | Read it as | Meaning |
|---|---|---|
| $a,b,c,\alpha,\beta,\gamma$ | "a, b, c; alpha, beta, gamma" | Scalars — lowercase (single numbers) |
| $\mathbf x,\mathbf y,\mathbf z$ | "x, y, z" | Vectors — bold lowercase |
| $\mathbf A,\mathbf B,\mathbf C$ | "A, B, C" | Matrices — bold uppercase |
| $\mathbf x^\top,\mathbf A^\top$ | "x transpose", "A transpose" | Transpose of a vector/matrix (flip rows↔columns) |
| $\mathbf A^{-1}$ | "A inverse" | Matrix inverse |
| $\langle\mathbf x,\mathbf y\rangle$ | "inner product of x and y" | [[math-linear-algebra-foundations\|Inner product]] |
| $\mathbf x^\top\mathbf y$ | "x transpose y" / "x dot y" | Dot product |
| $B=(\mathbf b_1,\mathbf b_2)$ | "B equals the tuple b-one, b-two" | Ordered tuple |
| $\mathbf B=[\mathbf b_1,\mathbf b_2]$ | "B, matrix of columns b-one, b-two" | Matrix of column vectors stacked horizontally |
| $\mathcal B=\{\mathbf b_1,\mathbf b_2\}$ | "the set b-one, b-two" | Set of vectors (unordered) |
| $\mathbb Z,\mathbb N$ | "the integers", "the naturals" | Integers; natural numbers |
| $\mathbb R,\mathbb C$ | "the reals", "the complex numbers" | Real; complex numbers |
| $\mathbb R^n$ | "R-n" / "real n-space" | $n$-dimensional real vector space |
| $\mathbf I_m$ | "identity (I) sub m" | Identity matrix $m\times m$ |
| $\mathbf 0_{m,n},\mathbf 1_{m,n}$ | "zeros / ones, m by n" | All-zeros / all-ones matrix |
| $\mathbf e_i$ | "e sub i" | Standard/canonical basis vector ($i$-th entry = 1) |

## Sets, logic & quantifiers

| Symbol | Read it as | Meaning |
|---|---|---|
| $\forall x$ | "for all x" | Universal quantifier |
| $\exists x$ | "there exists an x" | Existential quantifier |
| $a := b$ | "a is defined as b" | Definition (left side is being defined) |
| $a =: b$ | "b is defined as a" | Definition (right side is being defined) |
| $a\propto b$ | "a is proportional to b" | $a=\text{constant}\cdot b$ |
| $g\circ f$ | "g after f" / "g composed with f" | Function composition — apply $f$, then $g$ |
| $\iff$ | "if and only if" | Logical equivalence (each implies the other) |
| $\implies$ | "implies" | Logical implication |
| $\mathcal A,\mathcal C$ | "script A, script C" | Sets |
| $a\in\mathcal A$ | "a is in A" / "a, element of A" | Set membership |
| $\varnothing$ | "the empty set" | Set with no elements |
| $\mathcal A\setminus\mathcal B$ | "A minus B" / "A without B" | Set difference (in $\mathcal A$ but not $\mathcal B$) |
| $D$ | "D" | Number of dimensions ($d=1,\dots,D$) |
| $N$ | "N" | Number of data points ($n=1,\dots,N$) |

## Linear-algebra operators

| Symbol | Read it as | Meaning |
|---|---|---|
| $\dim$ | "dim" / "dimension" | Dimensionality of a vector space |
| $\mathrm{rk}(\mathbf A)$ | "rank of A" | [[math-linear-algebra-foundations\|Rank]] — number of independent columns |
| $\mathrm{Im}(\Phi)$ | "image of phi" | Image of a linear map $\Phi$ |
| $\ker(\Phi)$ | "kernel of phi" | Kernel / null space of $\Phi$ |
| $\mathrm{span}[\mathbf b_1]$ | "span of b-one" | [[math-linear-algebra-foundations\|Span]] — all combinations of the given vectors |
| $\mathrm{tr}(\mathbf A)$ | "trace of A" | Sum of the diagonal entries |
| $\det(\mathbf A)$ | "determinant of A" / "det A" | [[math-linear-algebra-foundations\|Determinant]] — signed volume-scaling factor |
| $\lvert\cdot\rvert$ | "absolute value" / "determinant of" | Modulus, or determinant (context-dependent) |
| $\lVert\cdot\rVert$ | "norm of" | Length/size of a vector (Euclidean unless stated) |
| $\mathbf x\perp\mathbf y$ | "x perp y" / "x orthogonal to y" | Vectors are orthogonal (dot product 0) |
| $V,\;V^\perp$ | "V"; "V perp" | Vector space; its orthogonal complement |
| $\lambda$ | "LAM-da" (lambda) | [[math-linear-algebra-foundations\|Eigenvalue]] or Lagrange multiplier |
| $E_\lambda$ | "E sub lambda" | Eigenspace for eigenvalue $\lambda$ |

## Calculus & optimisation

| Symbol | Read it as | Meaning |
|---|---|---|
| $\dfrac{\partial f}{\partial x}$ | "partial f partial x" / "d-f d-x, partial" | Partial derivative of $f$ w.r.t. $x$ |
| $\dfrac{\mathrm df}{\mathrm dx}$ | "d-f d-x" | Total derivative of $f$ w.r.t. $x$ |
| $\nabla$ | "nabla" (or "del") | [[math-notation-and-foundations\|Gradient]] — vector of all partial slopes |
| $f_*=\min_x f(x)$ | "f-star equals min over x of f" | Smallest value $f$ attains |
| $x_*\in\arg\min_x f(x)$ | "x-star, in arg-min over x of f" | The input(s) achieving the minimum ($\arg\min$ returns a set) |
| $\mathfrak L$ | "the Lagrangian" | Lagrangian (constrained-optimisation objective) |
| $\mathcal L$ | "the loss" / "negative log-likelihood" | [[kl-divergence-and-mle\|Negative log-likelihood]] |
| $\binom{n}{k}$ | "n choose k" | Binomial coefficient |

## Probability & statistics

| Symbol | Read it as | Meaning |
|---|---|---|
| $\Sigma_{n=1}^N x_n$ | "sum from n equals 1 to N of x-n" | Summation |
| $\Pi_{n=1}^N x_n$ | "product from n equals 1 to N of x-n" | [[chain-rule-of-probability\|Product]] |
| $\boldsymbol\theta$ | "THAY-ta" (theta) | Parameter vector (generative/decoder side) |
| $\mathbb E_X[\mathbf x]$ | "expectation of x (under X)" / "E of x" | [[monte-carlo-estimation\|Expectation]] — the average |
| $\mathbb V_X[\mathbf x]$ | "variance of x" | Variance — spread around the mean |
| $\mathrm{Cov}_{X,Y}[\mathbf x,\mathbf y]$ | "covariance of x and y" | How two variables move together |
| $X\perp\!\!\!\perp Y\mid Z$ | "X is independent of Y given Z" | [[conditional-independence\|Conditional independence]] |
| $X\sim p$ | "X is distributed as p" / "X drawn from p" | Sampling / distribution statement |
| $\mathcal N(\boldsymbol\mu,\boldsymbol\Sigma)$ | "normal (N) with mean mu, covariance sigma" | [[continuous-random-variables\|Gaussian]] — see [[math-notation-and-foundations#Reading the Normal (Gaussian) distribution\|the worked reading]] |
| $\mathrm{Ber}(\mu)$ | "Bernoulli of mu" | Bernoulli distribution (single coin flip) |
| $\mathrm{Bin}(N,\mu)$ | "binomial N, mu" | Binomial distribution |
| $\mathrm{Beta}(\alpha,\beta)$ | "beta of alpha, beta" | Beta distribution |

## Greek letters — quick pronunciation

| Letter | Read it as | Common vault use |
|---|---|---|
| $\alpha,\beta,\gamma$ | "AL-fa, BAY-ta, GAM-a" | generic scalars / rates / coefficients |
| $\delta,\epsilon$ | "DEL-ta, EP-si-lon" | small quantity; noise sample $\epsilon$ |
| $\theta,\phi$ | "THAY-ta, fy" (rhymes with *pie*; also "fee") | model params $\theta$ (decoder), $\phi$ (encoder/critic) |
| $\lambda,\mu$ | "LAM-da, mew" | eigenvalue/weight; mean |
| $\pi,\rho$ | "pie, roe" | constant/prior; correlation/ratio |
| $\sigma,\Sigma$ | "SIG-ma", "capital sigma" | std-dev/variance; covariance matrix or "sum" |
| $\Pi,\Phi,\nabla$ | "capital pie", "capital phi", "nabla/del" | product; a linear map; gradient |

## Concept definitions (prose, not just symbols)

Notation whose meaning needs a sentence, moved here from the foundations page so all lookups live in one place:

- **Single `|` vs double `||`.** $p(z\mid x)$ (single bar) is a **conditional probability** ("z given x"). $\mathrm{KL}(p\,\|\,q)$ (double bar) is a **divergence** — a distance-like measure between two distributions, not a probability. A *third* use: inside $\mathcal N(x\mid\mu,\sigma^2)$ the single bar reads **"with parameters"**, not "given".
- **$\hat p(x)$** ("p-hat") — the **empirical distribution**: the observed frequencies in a finite dataset, standing in for the true (unknown) $p_{\text{data}}$ (see [[monte-carlo-estimation]]).
- **$\phi$ vs $\theta$ convention.** $\theta$ = **generative/decoder** parameters; $\phi$ = **inference/encoder** (or discriminator/critic) parameters — $p_\theta(x\mid z)$ decoder, $q_\phi(z\mid x)$ encoder (see [[amortized-inference]], [[vae-autoencoder-perspective]]). Same letters reused for [[generative-adversarial-networks|GAN]]/[[wasserstein-gan|WGAN]] critics.
- **Posterior probability** — the updated probability of a hypothesis after conditioning on data, e.g. $p(z\mid x)$: "which latent explains this observation" (see [[gaussian-mixture-models|responsibility]], [[elbo]]).
- **Variance vs covariance** — variance is one variable's spread around its mean; covariance is how two variables move together. Both are entries of the covariance matrix $\Sigma$ (see [[continuous-random-variables]], [[gaussian-mixture-models]]).
- **Latent variable** — a variable in the model's structure that is never directly observed (see [[latent-variable-models]]).

## Abbreviations & acronyms

| Acronym | Expansion | Note |
|---|---|---|
| e.g. | *exempli gratia* (Latin) | "for example" |
| i.e. | *id est* (Latin) | "that is / this means" |
| i.i.d. | independent, identically distributed | the standard data assumption |
| GMM | [[gaussian-mixture-models\|Gaussian mixture model]] | |
| MLE | maximum likelihood estimation/estimator | see [[kl-divergence-and-mle]] |
| MAP | maximum a posteriori | MLE plus a prior |
| PCA | principal component analysis | |
| PPCA | probabilistic PCA | |
| ONB | orthonormal basis | see [[math-linear-algebra-foundations]] |
| REF | row-echelon form | |
| SPD | symmetric, positive definite | property of valid covariance matrices |
| SVM | support vector machine | |

Related: [[math-notation-and-foundations]], [[math-linear-algebra-foundations]], [[continuous-random-variables]], [[monte-carlo-estimation]].
