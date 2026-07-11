---
type: synthesis
flagged-updated: true
tags: [synthesis, generative-models, cs236, autoregressive, vae, flows, gans, ebm, score-based, diffusion, modern]
created: 2026-07-11
updated: 2026-07-11
sources: ["[[genmodel-families-map-chat-2026-07-11]]"]
---

# The Generative-Model Families, One Map

A bird's-eye comparison of **all seven** deep generative families from CS236 (Modules 1–10), plus a survey of what the field added after the course. Every family chases the **same** goal — invent fresh, believable examples ("new cats that belong in the pile") — which formally means getting a usable handle on the true data distribution $p(x)$ ([[generative-models]]). $p(x)$ over real images lives in a million-pixel space and is fantastically complex, so each family is a *different strategy for taming it*. This page is the connective tissue; the mechanics of each family live on its own page and are **not** repeated here.

## The three wishes

No family wins all three at once — the trade-offs below are the whole story:

1. **Sampling** — can I *quickly* produce a new sample?
2. **Likelihood** — can I ask "how real is *this* $x$?" and get a number? ([[density-estimation-evaluation]])
3. **Stability & quality** — is training well-behaved, and do samples look good? (see [[likelihood-vs-sample-quality]], [[sample-quality-metrics]])

## The thread: the villain is $Z$

The single obstacle that shapes the whole field is the **[[partition-function|normaliser $Z$]]** — the sum of $\exp(-E(x))$ over *every possible image*, needed to turn a score into a real probability, and hopelessly uncomputable (the vault's *cake you can never weigh*). How each family relates to $Z$ is the cleanest way to organise them:

```mermaid
flowchart TD
    P["Goal: handle p(x)<br/>(intractable — the villain is Z)"]
    P --> A["AUTOREGRESSIVE<br/>divide Z into bite-sized pieces<br/>(chain rule; each conditional sums to 1)"]
    P --> V["VAEs<br/>bound the likelihood<br/>(latent cause + ELBO)"]
    P --> F["FLOWS<br/>avoid Z by construction<br/>(invertible map, exact density)"]
    P --> G["GANs<br/>refuse probabilities entirely<br/>(likelihood-free contest)"]
    P --> E["EBMs<br/>live with Z<br/>(density up to a constant)"]
    P --> S["SCORE<br/>outsmart Z<br/>(gradient kills log Z)"]
    E -. "take the gradient" .-> S
    S --> D["DIFFUSION<br/>score across a noise schedule<br/>(tiny denoising steps)"]
    V -. "stack many noisy layers" .-> D
```

Plain reading: autoregressive models never face the monster whole — the [[chain-rule-of-probability|chain rule]] splits normalisation into one cheap softmax per token; VAEs invent a hidden cause $z$ and settle for a *lower bound* on the likelihood instead of the real thing; flows dodge $Z$ by only ever using invertible maps whose "stretch factor" is cheap; GANs sidestep it by never modelling probability at all; EBMs keep $Z$ and just avoid ever evaluating it; score-based models make $\log Z$ *vanish* by taking a gradient (a constant has zero slope — [[score-function]]); diffusion is score-based done robustly across many noise levels ([[score-based-sde]]) — and, viewed another way, a [[diffusion-as-hierarchical-vae|hierarchical VAE]] with a frozen encoder.

## The seven families at a glance

Each is a one-line pointer plus its running-example flavour — full detail on the linked page.

- **[[autoregressive-models|Autoregressive]] (M1–2)** — write the joint as a product of next-given-past conditionals ([[chain-rule-of-probability]]) and let one shared network predict each piece; like telling a story one word at a time, always conditioned on everything so far. **Exact** likelihood (multiply the conditionals), best-in-class on discrete data ([[discrete-generative-modeling]]); sampling is sequential and therefore slow ([[ancestral-sampling]]). The lineage runs [[fvsbn|FVSBN]] → [[nade|NADE]] → [[made|MADE]] → [[pixelrnn-pixelcnn|PixelCNN]] → Transformers. GPT-style LLMs are *literally* this family: chain rule with [[self-attention|causally-masked attention]] as the conditional. (The **Transformer** itself is an *architecture*, not a family — it can serve autoregression, diffusion ([[sedd|SEDD]]), or any other objective.)

- **[[variational-autoencoders|VAEs]] (M3)** — posit a hidden cause $z$ (a compact "gene code"), decode it to data, and train by maximising the [[elbo|ELBO]] — a tractable floor under the true log-likelihood — with the [[reparameterization-trick]] and an [[amortized-inference|amortised encoder]]. An *infinite mixture of Gaussians*: flexible, fast to sample, and it gives you a usable latent space; the price is that the likelihood is only ever **bounded**, and samples historically come out blurrier than GANs' ([[vae-autoencoder-perspective]]).

- **[[normalizing-flows|Flows]] (M6)** — knead simple Gaussian noise into data through a *reversible* map, tracking how much it stretches space ([[change-of-variables]]; the vault's *dough-stretching*). Determinant kept cheap by coupling-layer design ([[nice-real-nvp|RealNVP]]) or triangular autoregressive structure ([[maf-iaf|MAF/IAF]]). Gives **exact** $p(x)$ and fast sampling; expressiveness limited by the reversibility straitjacket (and $\dim(z) = \dim(x)$ — no compression).

- **[[generative-adversarial-networks|GANs]] (M7)** — a forger (generator) and a detective (discriminator) train each other until fakes pass 50/50; keep the forger ([[two-sample-tests]]). **Likelihood-free**: never touches $p(x)$. Stunning quality, fast one-shot sampling, but unstable and prone to **mode collapse** ([[wasserstein-gan|Wasserstein GAN]] smooths the critic to help; [[f-gan]] generalises the objective to any [[f-divergences|f-divergence]]).

- **[[energy-based-models|EBMs]] (M8)** — score every image by *energy* ($p(x)\propto e^{-E(x)}$); low energy = realistic = a valley to roll into. Train by [[contrastive-divergence]] ("make reality cheap, fantasies expensive"), sample by [[langevin-dynamics]] (roll downhill + jitter). Maximally flexible net; slow finicky [[markov-chain-monte-carlo|MCMC]] sampling; likelihood only known **up to $Z$**.

- **[[score-based-models|Score-based]] (M9)** — skip the map, learn only the **[[score-function|score]]** $\nabla_x\log p(x)$ (which way is uphill), so $\log Z$ drops out. Trained by [[denoising-score-matching|denoising]] — a net that removes noise is secretly learning the score. High quality, more stable than GANs; naive Langevin sampling fails in low-density regions ([[naive-langevin-failure-modes]]), fixed by noise-conditioning ([[noise-conditional-score-networks|NCSN]]).

- **[[diffusion-as-hierarchical-vae|Diffusion]] (M9–10)** — destroy data into noise step-by-step (free, no learning), then learn to **reverse one tiny step** ("predict the noise"). The *ink-in-water run backwards*; each reverse step follows the score at that noise level, so **diffusion = score-based across a noise schedule** — and simultaneously a hierarchical VAE whose ELBO collapses to denoising score matching. State-of-the-art quality for images/video/audio and stable training; sampling natively slow (hundreds of steps, though [[efficient-diffusion-sampling|fast variants]] cut this to a handful), and the [[diffusion-probability-flow-ode|probability flow ODE]] even recovers *exact* likelihoods when you're willing to pay for them. Underlies Stable Diffusion, DALL·E 2/3, and Midjourney; its discrete cousin ([[discrete-diffusion-sampling]], [[sedd|SEDD]]) grew into today's [[diffusion-language-models]].

## The trade-off table

| Family | Core philosophy | Exact $p(x)$? | Sampling | Quality | Stability |
|---|---|---|---|---|---|
| [[autoregressive-models\|Autoregressive]] (1–2) | Chain-rule, predict next given past | ✅ exact | 🐢 slow (sequential) | ⭐ Best (text) | ⭐ Stable |
| [[variational-autoencoders\|VAE]] (3) | Latent → decode; bound the likelihood | ⚠️ approx (ELBO) | ⚡ fast | Good | Stable |
| [[normalizing-flows\|Flows]] (6) | Reshape noise reversibly | ✅ exact | ⚡ fast | Good | Stable |
| [[generative-adversarial-networks\|GANs]] (7) | Forger vs. detective contest | ❌ none | ⚡ fast | Excellent | ⚠️ Unstable |
| [[energy-based-models\|EBMs]] (8) | Energy landscape, roll downhill | ⚠️ up to $Z$ | 🐢 slow | Good | Moderate |
| [[score-based-models\|Score]] (9) | Learn the uphill direction | ❌ not directly | 🐢 slow | Great | Stable |
| [[diffusion-as-hierarchical-vae\|Diffusion]] (9–10) | Un-noise, one tiny step at a time | ⚠️ approx (exact via [[diffusion-probability-flow-ode\|PF-ODE]], costly) | 🐢 slow* | ⭐ Best (images) | ⭐ Stable |

\*fast samplers ([[efficient-diffusion-sampling]]) narrow the gap to a few steps.

## One sentence each (the mnemonics)

- **Autoregressive** — tell the story one word at a time, each word conditioned on all the words so far.
- **VAE** — imagine a hidden cause, decode it, and settle for a guaranteed floor under the likelihood.
- **Flows** — knead simple noise into data, reversibly, tracking the stretch.
- **GANs** — a forger and a detective train each other until fakes are perfect.
- **EBMs** — score everything by energy; realistic = low energy = a valley to roll into.
- **Score** — never mind the map, just learn which way is uphill (and $Z$ vanishes).
- **Diffusion** — destroy data into noise the easy way, then run it backwards one tiny step at a time.

Why the modern field split the crown two ways: **autoregression rules text** (exact likelihood, and discrete data forecloses most rivals — [[discrete-generative-modeling]]) while **diffusion rules images/video/audio** (it inherits the score trick's escape from $Z$ *and* the stability of only ever undoing a tiny bit of noise per step). Everything since is largely hybridising the two.

## Beyond CS236 — the modern landscape (2023–2026)

Everything in this section is **modern development / extra knowledge**, not part of the CS236 syllabus. Most of it is not a *new* family but a recombination of the seven above.

- **[[flow-matching|Flow matching]]** — trains a continuous flow by regressing a velocity field onto *straight* noise→data paths; unifies [[normalizing-flows|flows]] and [[score-based-sde|diffusion]] and now powers Stable Diffusion 3, Flux, and Movie Gen. The clearest post-course shift in *how* diffusion-class models are trained.
- **Few-step generation** — progressive distillation and **consistency models** collapse the hundreds of denoising steps to one or a few ([[efficient-diffusion-sampling]]); the practical answer to diffusion's slow-sampling wish.
- **Latent diffusion + Diffusion Transformers (DiT)** — run diffusion in a VAE's compressed latent space ([[efficient-diffusion-sampling]]) and swap the U-Net for a [[self-attention|Transformer]] backbone; the DiT recipe scales like an LLM and underlies video generators such as Sora. A literal *marriage of families*: VAE (compression) + diffusion (generation) + Transformer (architecture).
- **[[diffusion-language-models|Diffusion language models]]** — [[sedd|SEDD]]'s recipe scaled to production (Mercury, Gemini Diffusion, LLaDA): parallel unmasking instead of left-to-right generation, ~5× faster decoding, natural infilling. The first credible challenge to autoregression on discrete data.
- **Tokenised autoregressive image/video generation** — the reverse hybrid: a VAE-like *discrete* tokenizer (VQ-VAE/VQGAN) turns images into "words", then a plain [[autoregressive-models|autoregressive]] Transformer generates them (DALL·E 1, Parti; visual autoregressive/VAR models revived this line in 2024–25 by predicting coarse-to-fine scales — the sculptor's chisels again).
- **Hybrid AR + diffusion** — frontier multimodal systems increasingly use an autoregressive backbone for reasoning/text with a diffusion head for pixels (and dLLMs initialised *from* AR checkpoints) — the family boundary itself is dissolving.
- **State-space models (Mamba)** — not a new generative family but a new *conditional parameteriser* for autoregression: linear-time sequence mixing replacing $O(n^2)$ [[self-attention]], same chain-rule likelihood underneath.
- **Quiet EBM/score renaissance** — energy-based ideas persist inside the others: guidance ([[diffusion-guidance]]) is Bayes-rule energy composition, and [[product-of-experts]]-style composition of diffusion models is an active research line.

## Contradictions & corrections log

- Earlier drafts said diffusion has no exact likelihood; per [[diffusion-probability-flow-ode]] the deterministic ODE twin *does* yield exact likelihoods (at high compute) — table updated 2026-07-11.
- "Diffusion is state-of-the-art" needs a domain qualifier as of 2026: images/video/audio yes; text still belongs to autoregression, with [[diffusion-language-models]] closing the gap.

Related: [[generative-models]], [[partition-function]], [[score-function]], [[likelihood-vs-sample-quality]], [[conditional-generation]], [[flow-matching]], [[diffusion-language-models]].
