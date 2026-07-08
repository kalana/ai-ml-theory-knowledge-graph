---
type: lecture
status: to-read
tags: [cs236, score-matching, energy-based-models, generative-models, diffusion, sde]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.1-Score-Matching-notes]]", "[[7.1.2-Noise-Contrastive-Estimation-notes]]", "[[7.1.3-Training-Score-Based-Models-notes]]", "[[7.1.4-Denoising-and-Slicing-Score-Matching-notes]]", "[[7.2.1-Langevin-Dynamic-Sampling-notes]]", "[[7.2.2-Annealed-Langevin-Dynamics-notes]]", "[[7.2.3-Training-Annealed-Langevin-Dynamics-notes]]", "[[7.2.4-Generative-Modeling-via-Stochastic-Differential-Equations-notes]]"]
---

# CS236 Lecture 7 — Score Matching, Noise Contrastive Estimation & Diffusion

Covers Module 7. **7.1** trains score-based models (7.1.1–7.1.4: score matching, NCE, score-based models, denoising/sliced score matching). **7.2** turns a trained score into actual samples (7.2.1–7.2.4: diagnosing naive Langevin's failures, annealed Langevin dynamics / NCSN, training recipe, and the continuous-time SDE unification). The arc: having identified that [[contrastive-divergence|CD]] and [[langevin-dynamics|Langevin-based MCMC]] are too slow to embed inside [[energy-based-models|EBM]] training ([[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]], [[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]), this module finds two sampling-free escape routes — score matching and NCE — pushes score matching to its scalable form, diagnoses why naively sampling from it fails, and fixes that with the noise-schedule idea that **is** diffusion.

## 7.1 — Training score-based models

## 7.1.1 — Score Matching

Recall the [[score-function|score]] $\nabla_x\log p(x)$: at every point, an arrow pointing "which way is more probable, and how steeply." A distribution is like a terrain; the score is the field of uphill arrows drawn on it. Key fact: two terrains with identical arrow-fields everywhere are the same terrain (up to overall height offset — which normalisation fixes). So instead of matching *probabilities* (needs $Z$), match *arrows*.

That's the **[[fisher-divergence]]** — the average squared difference between the model's arrows and the data's arrows, evaluated at data points — replacing KL. The model's arrows $\nabla_x f_\theta(x)$ are $Z$-free, but the *data's* arrows are unknown (data is a bag of samples, not a formula). Hyvärinen's 2005 **integration-by-parts trick** eliminates them, leaving a loss computed on samples alone ([[score-matching]]):

$$J(\theta) = \mathrm{const} + \mathbb{E}_{x\sim p_{\text{data}}}\!\left[\tfrac12\|\nabla_x f_\theta(x)\|^2 + \mathrm{tr}(\nabla_x^2 f_\theta(x))\right].$$

Read it as: *make your arrows small at data points* (first term — data should sit at flat hilltops, where the gradient vanishes) *and curving downward around them* (second term — hilltops, not saddle points). No $Z(\theta)$, no MCMC, no model samples — **shape $p_\theta$ so data points sit exactly on its hills**. Worked on a 1D Gaussian EBM, the estimator collapses to the sample mean, matching MLE exactly. The catch: the trace term asks for the *diagonal of a Hessian* — how each output dimension curves along its own axis — which costs $O(d)$ backward passes ($d$ = number of pixels). Fine in 1D, prohibitive at image scale.

## 7.1.2 — Noise Contrastive Estimation

A second sampling-free route, borrowed from GAN-style classification. Idea: **learning to *tell data from noise* forces you to learn the data distribution itself.** [[noise-contrastive-estimation|NCE]] trains a binary classifier on "real sample or drawn from a known noise distribution $p_n$?" — but constrains the classifier to the specific functional form $D_\theta(x) = p_\theta(x)/(p_\theta(x)+p_n(x))$, built from the model density. Under that constraint, the *only* way the classifier can succeed at its ordinary cross-entropy task is for $p_\theta \to p_{\text{data}}$: the classifier's optimal answer mathematically requires the true density ratio. The [[partition-function]] $Z$ is handled with almost comic bluntness — promote it to just another **learnable scalar parameter** — and in the population limit it converges to the true $Z(\theta^\star)$ anyway. Choice of $p_n$ is critical: if noise is trivially distinguishable from data (uniform static vs photos), the classifier wins without learning anything fine-grained — like practising against a hopeless opponent. **Flow Contrastive Estimation** fixes this by *learning* $p_n$ adversarially via a normalising flow, recovering a GAN-style minimax where the noise keeps getting harder.

## 7.1.3 — Training Score-Based Models

If score matching only ever touches the score, why model an energy at all? **[[score-based-models|Score-based models]]** replace the scalar energy $f_\theta$ with a vector-valued network $s_\theta:\mathbb{R}^d\to\mathbb{R}^d$ that outputs the arrow-field directly — one input in, one arrow out. This drops the requirement that the arrows be a *conservative* field, i.e. actually the gradient of some single height function. (Intuition: a gradient field can never contain a vortex — arrows circling a loop — because walking a closed loop on a terrain returns you to the same height. A free vector field can.) Strictly more flexible than an EBM, at the cost of losing any explicit density $p_\theta(x)$ — you know which way is uphill everywhere without ever being told the altitude. Trained with the same Fisher-divergence/Hyvärinen loss, now with a **Jacobian trace** (divergence) in place of the Hessian trace — same $O(d)$ bottleneck, one backward pass cheaper than the EBM version.

## 7.1.4 — Denoising and Sliced Score Matching

Two fixes for the $O(d)$ trace bottleneck. **[[denoising-score-matching|DSM]]** (Vincent 2011) blurs each data point with Gaussian noise and targets the score of the *blurred* distribution — and Vincent's identity collapses the whole loss into plain **noise-prediction MSE**: $\mathbb{E}[\|\hat\epsilon_\theta(x+\sigma\epsilon)-\epsilon\|^2]$. In words: *add known noise to an image, ask the network to guess exactly which noise you added.* That humble denoising exercise is secretly score estimation — **Tweedie's formula** ($\mathbb{E}[x\mid\tilde x] = \tilde x + \sigma^2\nabla_{\tilde x}\log q_\sigma(\tilde x)$) says the best guess at the clean image is the noisy one *plus a step along the score*, so knowing how to denoise = knowing the score. Biased (you learn the blurred distribution's score, not the clean one's) but variance-free and $O(1)$ — this is the loss inside every DDPM/EDM/Stable-Diffusion training loop. **[[sliced-score-matching|SSM]]** (Song et al. 2019) instead checks the arrow-fields along a single random direction $v$ per step — like comparing two 3D wind fields by repeatedly probing random 1D slices — turning the trace into a Hutchinson-estimator Hessian-vector product: unbiased, $O(1)$ per step, but noisier. DSM dominates modern practice; SSM is preferred when an unbiased *clean-data* score is specifically needed.

## 7.2 — From a trained score to samples: diffusion is born

### 7.2.1 — Why naive Langevin sampling fails

Plug a trained $s_\theta$ into [[langevin-dynamics|Langevin dynamics]] — start from random noise, follow the arrows — and it breaks on every real dataset, for three principled reasons ([[naive-langevin-failure-modes]]):

- **Manifold problem** — real images occupy a razor-thin sliver of pixel space (change one pixel arbitrarily and it's still "image-like"? no — almost all of pixel space is static). On a thin sliver, density spikes and the score blows up or is undefined.
- **Low-density-region problem** — the score-matching loss is an average *over data*, so the network is only ever graded near data. A random initialisation lands in the vast empty region between modes, where the network was never trained: the compass is confidently wrong exactly where you start. Like having survey maps only of the two towns, then being parachuted into the desert between them.
- **Mode-weight problem** — $\nabla_x\log[\pi\, p(x)] = \nabla_x\log p(x)$: multiplying a mode's weight by any constant doesn't change the arrows around it. If 90% of data is cats and 10% dogs, the score fields near each cluster are *identical* to the 50/50 case — mixture weights are exactly invisible to the score, so samples come out with wrong proportions.

All three are structural, not tuning issues.

### 7.2.2–7.2.3 — Annealed Langevin Dynamics & Noise-Conditional Score Networks

The fix ([[noise-conditional-score-networks]]) is one idea: **noise is scaffolding.** Blurring the data with heavy Gaussian noise fattens the thin manifold into a cloud, floods the empty regions with density (so the score is trained *everywhere*), and lets mode weights leak into the arrows. But heavy noise destroys detail — so use *many* noise levels: train one score network $s_\theta(x,\sigma)$ across a **geometric schedule** of noise levels via [[denoising-score-matching|DSM]], weighted by $\lambda(\sigma)=\sigma^2$ (giving a clean epsilon-prediction loss), then sample by **annealed Langevin dynamics**: run Langevin at the heaviest noise (reliable compass everywhere, blurry destination), then use where you landed as the starting point at the next-lower noise level, and so on down to near-clean data. Like a sculptor: rough shape first, then progressively finer chisels. Schedule endpoints by heuristic: $\sigma_1\approx$ max pairwise data distance (noise big enough to connect all modes), $\sigma_L\approx$ imperceptibility threshold. This is NCSN (Song & Ermon 2019) — the first score-based model to beat GANs on real images, and (per Ho et al. 2020) mathematically the same algorithm as DDPM.

### 7.2.4 — The continuous-time SDE unification

Take $L\to\infty$: the noise schedule stops being a ladder of discrete levels and becomes a continuous time axis $t\in[0,T]$, and the forward noising process becomes a **[[score-based-sde|stochastic differential equation]]** $dx=f(x,t)dt+g(t)dW_t$ (Song et al. 2021) — "an equation describing a particle continuously drifting and being jostled," here dissolving data into noise like ink diffusing in water. Anderson's classical result: the *reverse-time* movie of such a process is also an SDE, and writing it down requires exactly one unknown — the time-conditional score. So the trained network suffices to run noise backwards into data; annealed Langevin is one specific discretisation of this reverse SDE. Bonus: there is a deterministic **probability flow ODE** — same distribution of outcomes at every time, but no randomness, each noise sample tracing a single smooth path to a single image — which turns any diffusion model into a **continuous normalising flow** with exact log-likelihoods, and is the basis of every fast modern sampler (DDIM, DPM-Solver, EDM).

## Where this leads

The full EBM → score-matching → diffusion arc across modules 6–7: [[energy-based-models|6.1.2]] (EBM, intractable $Z$) → [[contrastive-divergence|6.1.3]] (CD, needs MCMC) → 6.1.4 (Langevin, too slow) → [[score-matching|7.1.1]] (no $Z$, but $O(n)$ Hessian) → [[noise-contrastive-estimation|7.1.2]] (alternative, learn $Z$) → [[score-based-models|7.1.3]] (more flexible, still $O(d)$) → [[denoising-score-matching|7.1.4]] ($O(1)$, scalable) → [[naive-langevin-failure-modes|7.2.1]] (diagnosis) → [[noise-conditional-score-networks|7.2.2–7.2.3]] (NCSN + annealed Langevin, the remedy) → [[score-based-sde|7.2.4]] (continuous-time unification with DDPM, DDIM, and modern fast samplers). This is the technical foundation of Module 8/10's diffusion models — Stable Diffusion, Imagen, DALL-E, Sora all descend directly from this arc.
