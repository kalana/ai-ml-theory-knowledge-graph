---
type: concept
flagged-updated: true
tags: [foundations, mathematics, probability]
created: 2026-07-13
updated: 2026-07-13
sources: []
---

# Probability Density

A **probability density function (PDF)**, written $p(x)$, is how a [[math-probability-distributions|probability distribution]] is described for a *continuous* random variable — one that can take any real value in a range (a height, a temperature, a pixel intensity). It is the continuous counterpart of the discrete PMF, but with one subtlety that trips up almost everyone the first time: **density is not probability**. This page unpacks that. (Standard probability theory; builds on [[continuous-random-variables]] and [[math-probability-distributions]].)

## Why we can't just use probabilities

For a die there are six outcomes, so handing each a $1/6$ slice works fine. But a continuous variable has *infinitely many* possible values packed into any interval — pick "exactly 1.70000… metres tall" and the probability of hitting that precise real number is **zero** (there's always another value one-billionth closer). If every single point has probability zero, how can anything have positive probability?

The resolution: stop asking about single points and ask about **intervals**. The chance of a height landing *between* 1.69 m and 1.71 m is perfectly positive. To capture that we describe the variable with a *curve* whose **area** over an interval gives the probability of landing in it.

## Definition — area is probability

A PDF $p(x)$ is a function satisfying:

$$p(x)\ge 0 \ \text{ for all } x, \qquad \int_{-\infty}^{\infty} p(x)\,dx = 1,$$

and probability is read off as **area under the curve** between two limits:

$$P(a\le X\le b)=\int_a^b p(x)\,dx.$$

Plain reading: the curve is never below zero, the *total* area under it is exactly $1$ (the whole cake again — see [[math-probability-distributions]]), and to get the probability of any range you find the area of the slab sitting under the curve over that range.

![[density-area-under-curve.svg]]

The shaded slab *is* the probability $P(a\le X\le b)$. Widen the interval and the slab grows; shrink it to a single point ($a=b$) and the slab has zero width, hence zero area — recovering the "any exact value has probability 0" fact from above.

## The crucial twist: density ≠ probability

Because probability is *area* (height × width), the **height** $p(x)$ on its own is **not** a probability — it is a *rate*: probability **per unit of $x$**, i.e. how densely probability is packed near that point. (Compare mass density in physics: $8\,\text{g/cm}^3$ isn't a mass; multiply by a volume to get a mass. Here, multiply the density by a little width $dx$ to get a little probability $p(x)\,dx$.)

The consequence surprises people: **a density can be greater than 1.** Only the *area* is capped at 1, never the height.

![[density-height-can-exceed-one.svg]]

Both curves are valid densities enclosing area exactly $1$. The wide one (large spread) is short — its peak is about $0.40$. The narrow one (small spread) has to be *tall* to fit the same unit of area into a thin interval — its peak reaches about $2.0$, well above the dashed "height = 1" line. Squeeze a distribution into a smaller region and its density must spike upward to conserve total area. This exact "squeeze the region → spike the density" bookkeeping is the volume-change idea behind [[change-of-variables|change of variables]] and the [[math-jacobian|Jacobian determinant]] that powers [[normalizing-flows|normalizing flows]].

## A density is the limit of a histogram

Where does the curve come from intuitively? Take many samples of the variable, bin them into a **histogram**, and scale each bar's height so the *total area* of the bars is 1 (a "density-normalised" histogram). Now use narrower and narrower bins with more and more data: the jagged skyline smooths into a continuous curve — that limiting curve *is* the PDF. This is exactly the picture that motivates [[density-estimation|density estimation]] (recovering $p$ from a finite sample) and its smoothed cousin, kernel density estimation.

## The two named densities used constantly in the vault

**Gaussian (normal)** $X\sim\mathcal N(\mu,\sigma^2)$ — the bell curve:

$$p(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\!\Big(-\frac{(x-\mu)^2}{2\sigma^2}\Big).$$

Plain reading: highest at the centre $\mu$ (where the $(x-\mu)^2$ gap is zero), falling off symmetrically; $\sigma$ sets the width; the $1/(\sigma\sqrt{2\pi})$ out front is the normaliser that forces the area to $1$. Note directly from the formula: a small $\sigma$ makes that leading factor large, so a narrow Gaussian's peak exceeds 1 — the figure above in algebra. (For reading $\mathcal N(x\mid\mu,\sigma^2)$ aloud, see [[math-notation-and-foundations]].)

**Uniform** $X\sim\text{Uniform}(a,b)$: a flat density of height $\tfrac{1}{b-a}$ on $[a,b]$ and zero elsewhere. If $b-a<1$ the height is above 1 — the simplest possible example of a legal density exceeding 1 (a $\text{Uniform}(0,0.5)$ has constant height $2$).

## Why generative modelling lives and dies on densities

Any model with a **tractable density** $p_\theta(x)$ can be trained by maximum likelihood and scored by held-out log-likelihood / bits-per-dim ([[density-estimation-evaluation]]) — this is the whole game for [[autoregressive-models|autoregressive models]] and [[normalizing-flows|flows]]. Models *without* an easy density have to work around it: [[variational-autoencoders|VAEs]] optimise the [[elbo|ELBO]] (a lower bound), [[energy-based-models|energy-based models]] carry an intractable normaliser (the [[partition-function|partition function]]), and [[generative-adversarial-networks|GANs]] give up on density entirely. The density is the quantity that decides which of these camps a model falls into.

Related: [[math-probability-distributions]], [[continuous-random-variables]], [[density-estimation]], [[change-of-variables]], [[math-jacobian]], [[density-estimation-evaluation]], [[math-notation-and-foundations]].
