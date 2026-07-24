---
type: index
updated: 2026-07-22


---

# Index

Catalog of every wiki page. Updated on every ingest.

## Meta

- [[reading-status]] — Dataview listing of sources by reading status (to-read / skimmed / digested / flagged-updated)

## Concepts

- [[math-notation-and-foundations]] — maths *theory/intuition*: eigenvectors/eigenvalues, derivatives as linear approximation & gradient-descent analogy, function signatures, convexity/Jensen's inequality, reading the Normal distribution aloud
- [[math-symbols-reference]] — the maths *lookup index*: every symbol with "how to read it aloud" (pronunciations) + meaning, grouped tables (algebra/logic/calculus/probability), Greek-letter guide, acronyms, and the prose notation glossary (φ/θ, `|` vs `‖`, p-hat, posterior, latent)
- [[math-linear-algebra-foundations]] — linear-algebra mechanics: dot/inner product, projections, basis & span, matrices as maps, determinant/inverse, change of basis, orthonormal bases & Gram–Schmidt, eigen-decomposition, PageRank/power method
- [[math-jacobian]] — the Jacobian matrix (all partial derivatives; best local linear map) & its determinant (local volume-change factor); the engine of change-of-variables and the central object of flows; polar-coordinate worked example; ties to score/probability-flow-ODE (includes a note disambiguating it from the unrelated Jacobi iterative method)
- [[math-probability-distributions]] — what a probability distribution is: outcomes/sample space/events, PMF (dice/coin), normalisation, CDF, joint/marginal/conditional; discrete-vs-continuous; the foundational noun of the vault (with figures)
- [[math-probability-density]] — the continuous PDF; density ≠ probability (height is a rate, can exceed 1; only area is capped at 1); area-under-curve = probability; histogram limit; Gaussian/uniform (with figures)
- [[density-estimation]] — the task of recovering a density from samples: histogram → KDE, parametric vs non-parametric, curse of dimensionality, and how each generative-model family solves it (with figure); distinct from density-estimation-evaluation (the *scoring* page)
- [[generative-models]] — what a generative model is; three pillars (representation, learning, inference); family taxonomy and trade-offs
- [[curse-of-dimensionality]] — exponential state spaces, parameter-count progression, why structure is mandatory
- [[chain-rule-of-probability]] — universal joint decomposition; no savings alone; foundation of autoregressive models
- [[conditional-independence]] — the structural assumption that tames dimensionality; hard (PGM) vs soft (neural) forms
- [[bayesian-networks]] — DAG + CPDs; validity, parameter counting, student-network example; pivot to neural conditionals
- [[ancestral-sampling]] — exact sequential sampling from chain-rule/BN factorisations
- [[generative-vs-discriminative]] — two factorisations of p(Y,X); NB⊂LR asymmetry; what generative models buy
- [[naive-bayes]] — simplest generative classifier; conditional independence given class; double-counting caveat
- [[logistic-regression]] — canonical discriminative classifier; sigmoid; building block of FVSBN
- [[autoregressive-models]] — chain rule + neural conditionals; exact density, sequential sampling; weight tying; FVSBN→Transformer progression (preview)
- [[neural-networks]] — from logistic regression to hidden layers; universal approximation; output heads; weight tying
- [[continuous-random-variables]] — PDFs, Gaussian, uniform; all discrete machinery carries over (sums → integrals)
- [[latent-variable-models]] — hidden-cause models Z→X; marginalisation; expressiveness ladder GMM→VAE
- [[gaussian-mixture-models]] — discrete latent blending Gaussians; two-humped heights example
- [[variational-autoencoders]] — Z→X with neural decoder; infinite Gaussian mixture; ELBO/reparameterisation pending (preview)
- [[energy-based-models]] — $p_\theta(x)=\exp(f_\theta(x))/Z(\theta)$ for any net; max flexibility, intractable $Z$; softmax & autoregressive as special cases
- [[partition-function]] — the normalising volume $Z(\theta)$; cake intuition; why it's intractable; ratios/gradients that avoid it
- [[exponential-family]] — $h(x)\exp(\theta\cdot T(x)-A(\theta))$; closed-form $Z$; EBMs generalise it; moment matching
- [[contrastive-divergence]] — MLE training of EBMs; positive minus negative phase; $\nabla_\theta\log Z=\mathbb{E}_{p_\theta}[\nabla_\theta f]$; one-sample estimator
- [[markov-chain-monte-carlo]] — sampling via chains with $p_\theta$ stationary; detailed balance; Metropolis-Hastings; $Z$-free; slow mixing
- [[langevin-dynamics]] — score-guided MCMC; follow $\nabla_x f_\theta$ + Gaussian noise; ULA vs MALA; engine of diffusion samplers
- [[score-function]] — $\nabla_x\log p_\theta=\nabla_x f_\theta$, $Z$-free; sampling vs training gradient asymmetry; links forward to score matching / score-based models
- [[product-of-experts]] — multiply normalised experts + renormalise; soft AND vs mixture's soft OR; an EBM
- [[fisher-divergence]] — average squared distance between scores; valid divergence; Stein's-identity link to KL
- [[score-matching]] — Hyvärinen's integration-by-parts trick; trains an EBM via Fisher divergence, no $Z$, no MCMC; $O(n)$ Hessian bottleneck
- [[noise-contrastive-estimation]] — real-vs-noise logistic regression with EBM-constrained discriminator; learns $Z$ as a free parameter; FCE variant
- [[score-based-models]] — vector-valued $s_\theta$ replaces the energy; strictly more flexible than an EBM; loses explicit density
- [[denoising-score-matching]] — Vincent's identity; score matching collapses to noise-prediction MSE; engine of diffusion training
- [[sliced-score-matching]] — random-projection Hutchinson trace estimator; unbiased clean-data score, $O(1)$ per step
- [[naive-langevin-failure-modes]] — manifold / low-density-region / mode-weight problems with plugging a trained score into Langevin
- [[noise-conditional-score-networks]] — NCSN + annealed Langevin dynamics; geometric noise schedule; epsilon-prediction loss
- [[score-based-sde]] — continuous-time forward/reverse SDE; probability flow ODE; diffusion as continuous normalising flow
- [[density-estimation-evaluation]] — held-out log-likelihood; likelihood = compression; perplexity/bits-per-dim; ELBO/KDE workarounds
- [[sample-quality-metrics]] — Inception Score, FID, KID; HYPE human eval; none detect memorisation
- [[representation-evaluation]] — V-measure clustering, reconstruction fidelity, disentanglement (provably impossible unsupervised)
- [[prompting]] — task-as-text; prompting vs fine-tuning; HELM/BIG-bench holistic LM evaluation
- [[diffusion-as-hierarchical-vae]] — DDPM = fixed-encoder hierarchical VAE; ELBO collapses exactly to denoising score matching
- [[diffusion-probability-flow-ode]] — predictor/corrector unification; deterministic ODE twin; exact likelihoods; SDE-vs-ODE trade-off
- [[efficient-diffusion-sampling]] — DDIM, higher-order/parallel solvers, progressive distillation, consistency models, latent diffusion
- [[diffusion-guidance]] — Bayes' rule + vanishing normaliser; classifier guidance; classifier-free guidance; guidance scale
- [[conditional-generation]] — the $p(x\mid y)$ paradigm; one shared landscape, $y$ as selector; class-embedding vs caption cross-attention; $p(x)\to p(x\mid y)\to$ text; feature sharing = generalisation; cVAE/cGAN/guidance/EBM unification
- [[projection-discriminator]] — theoretically-optimal conditional-GAN discriminator $y^\top(A\varphi(x)+b)$; why label-concatenation is naive; one-hot selects a class-specific linear projection of image features
- [[diffusion-inpainting]] — replacement method: re-impose the (noised-to-timestep-$t$) known pixels at every reverse step so the model's fill stays coherent; mask-blend, seam-avoidance tip, photo-layers analogy
- [[causal-masking]] — the "no peeking" invariant unifying MADE, causal attention, and masked convolutions
- [[self-attention]] — query/key/value soft lookup; causal mask; parallel training vs. sequential RNNs
- [[kl-divergence-and-mle]] — forward KL = MLE = compression; mode-covering vs. mode-seeking; forward vs. reverse KL
- [[monte-carlo-estimation]] — unbiased/consistent sample averages; two-layer MC in SGD; bias-variance trade-off
- [[elbo]] — Evidence Lower Bound; importance-sampling+Jensen and KL-gap derivations; tightness iff q = true posterior
- [[variational-inference]] — parametric family q_φ; per-data-point φ; two-curve picture; EM connection; scalability wall
- [[reparameterization-trick]] — z = g_φ(ε) moves gradients out of the sampling measure; Gaussian case; fails for discrete z
- [[amortized-inference]] — shared encoder network replaces per-point φ table; amortisation gap; full VAE training loop
- [[vae-autoencoder-perspective]] — ELBO = reconstruction − KL-to-prior; posterior collapse; β-VAE; Alice/Bob compression reading
- [[change-of-variables]] — push a density through an invertible map; 1D/linear/nonlinear Jacobian-determinant rescaling
- [[normalizing-flows]] — deterministic invertible decoder; exact closed-form likelihood; composition; triangular-Jacobian speed fix
- [[likelihood-vs-sample-quality]] — lottery-machine and memorisation counterexamples; likelihood ≠ sample quality; motivates GANs
- [[two-sample-tests]] — learned discriminator replaces hand-picked test statistics; optimal discriminator = Bayes-rule density ratio
- [[generative-adversarial-networks]] — minimax game; generator secretly minimises JSD; mode collapse, non-saturating loss
- [[f-divergences]] — one convex-$f$ template generates KL, reverse-KL, JSD, TV, Hellinger; Jensen non-negativity proof
- [[discrete-generative-modeling]] — why flows/GANs/embed-then-round diffusion fail on lattice data; autoregression as the one escape (probability vectors, not tokens, are continuous)
- [[concrete-score]] — finite-difference analogue of the score; ratio table $p(y)/p(x)$ over one-token edits; score entropy → denoising score entropy
- [[discrete-diffusion-sampling]] — forward/reverse continuous-time Markov chains; rate matrices; reverse rate = concrete score × forward rate; $\tau$-leaping; infilling
- [[discrete-diffusion-likelihood-bound]] — denoising score entropy reweighted = diffusion ELBO = perplexity upper bound; forward-KL/leakage subtlety
- [[flow-matching]] — **(beyond CS236)** velocity-field regression onto straight noise→data paths; unifies flows + diffusion; powers SD3/Flux/Movie Gen
- [[diffusion-language-models]] — **(beyond CS236)** SEDD scaled to production (Mercury, Gemini Diffusion, LLaDA); parallel unmasking vs left-to-right; infilling; latency wins

## Entities

- [[restricted-boltzmann-machines]] — binary visible+hidden EBM; factorised $p(z\mid x)$; stacked-RBM pretraining; first deep generative model that worked
- [[fvsbn]] — logistic-regression conditionals, unshared, $O(n^2)$; linear ⇒ blurry samples
- [[nade]] — tied first-layer weights; $O(nd)$; running-sum speed-up
- [[made]] — masked autoencoder, all conditionals in one pass; RNN as the alternative route
- [[pixelrnn-pixelcnn]] — masked convolutions (Mask A/B); blind-spot bug; likelihood as anomaly score
- [[nice-real-nvp]] — coupling layers; additive (volume-preserving) vs affine (scaled) transforms
- [[maf-iaf]] — continuous autoregressive models as flows; fast-likelihood/fast-sampling mirror pair; Parallel WaveNet distillation
- [[f-gan]] — Fenchel conjugate rewrites any f-divergence as a sample-only critic objective; JSD = special case
- [[wasserstein-gan]] — Earth-Mover distance via Kantorovich-Rubinstein duality; 1-Lipschitz critic; fixes disjoint-support vanishing gradients
- [[bigan]] — encoder trained adversarially via pair-discriminator; forces E = G⁻¹; VAE-style features with no ELBO
- [[sedd]] — Score Entropy Discrete Diffusion; non-causal transformer trained/sampled/evaluated via the concrete score; matches or beats GPT-2 on generation quality and near-matches on perplexity


## Sources

Source summary pages live in `raw/sources/` and are **graph-hidden** (linkable, but excluded from the global graph); course notes are catalogued under Courses, raw files under `raw/cs236/`.

- [[conditional-generation-chat-2026-07-11]] — chat walkthrough: why generative models learn $p(x\mid y)$ not $p(x)$; digested into [[conditional-generation]]
- [[genmodel-families-map-chat-2026-07-11]] — study summary of Modules 6–10 as five strategies for taming $p(x)$; digested into [[generative-model-families-(synth)]]
- [[xcs236-ta-notes-flows-gans-2026-07-11]] — TA practical study notes (flows & GANs); net-new: [[projection-discriminator]], two-vanishing-gradient-problems note
- [[xcs236-ta-notes-score-diffusion-2026-07-11]] — TA practical study notes (score & diffusion); net-new: [[diffusion-inpainting]], the DDPM↔DDIM $\eta$ continuum
- [[mml-table-of-symbols-2026-07-11]] — MML Table of Symbols & Acronyms (pasted image); digested into [[math-symbols-reference]]
- [[mml-linear-algebra-formula-sheet-2026-07-11]] — MML linear-algebra formula sheet; digested into [[math-linear-algebra-foundations]]
- [[basque-first-llm-eichler-2026]] — position paper proposing training-language curriculum order (Basque-first vs. English-first pretraining) as an unexplored axis of representational geometry; source for [[sinhala-first-llm-pretraining]]


## Courses

### CS236 — Deep Generative Models (Stanford)

- [[cs236-lecture-01]] — Foundations: intro to generative modelling (1.1.1), curse of dimensionality & Bayesian networks (1.1.2), generative vs discriminative (1.1.3), neural models & continuous variables (1.1.4)
- [[cs236-lecture-02]] — Autoregressive architectures & training: FVSBN (2.1.1), NADE (2.1.2), MADE/RNNs (2.1.3), attention/PixelCNN (2.1.4), KL divergence & MLE (2.2.1), Monte Carlo estimation & SGD (2.2.2)
- [[cs236-lecture-03]] — Latent variable models & the VAE: mixture of models (3.1.1), VAE generative model (3.2.1), variational inference & ELBO (3.2.2–3.2.3), reparameterisation & amortised inference (3.2.4), autoencoder perspective (3.2.5)
- [[cs236-lecture-04]] — Normalizing flow models: invertible transformations & change of variables (4.1.1), flow learning & inference (4.1.2), NICE & Real-NVP (4.1.3), continuous autoregressive models as flows / MAF & IAF (4.1.4), recap: likelihood vs. sample quality (4.1.5)
- [[cs236-lecture-05]] — Generative adversarial networks: two-sample tests via a discriminator (5.1.1), the GAN minimax game & JSD (5.1.2), f-divergences (5.2.1), f-GAN (5.2.2), Wasserstein GAN (5.2.3), BiGAN (5.2.4)
- [[cs236-lecture-06]] — Energy-based models: parameterizing distributions & the normalisation constraint (6.1.1), EBMs (6.1.2), contrastive divergence (6.1.3), sampling with MCMC & Langevin dynamics (6.1.4)
- [[cs236-lecture-07]] — Score matching, NCE & diffusion: score matching (7.1.1), NCE (7.1.2), score-based models (7.1.3), denoising/sliced score matching (7.1.4), naive Langevin failure modes (7.2.1), annealed Langevin/NCSN (7.2.2–7.2.3), SDE unification (7.2.4)
- [[cs236-lecture-08]] — Evaluating generative models: density estimation & compression (8.1.1), sample quality (8.1.2), latent representations & prompting (8.1.3)
- [[cs236-lecture-09]] — The diffusion unification: diffusion as hierarchical VAE (9.1.1), diffusion as flow models parts I–II (9.1.2–9.1.3), efficient sampling (9.1.4), conditional generation/guidance (9.1.5)
- [[cs236-lecture-10]] — Discrete diffusion models: why discrete modeling is hard (10.1.1), the concrete score & score entropy (10.1.2), sampling via reverse CTMC (10.1.3), evaluating likelihood / perplexity bound (10.1.4)

## Projects

*(no active projects yet)*

### Project ideas

- [[research-project-ideas]] — backlog listing of not-yet-active research directions
  - [[sinhala-first-llm-pretraining]] — would Sinhala-first pretraining (vs. fine-tuning an English-first model with Sinhala) produce a differently-structured representation of argument structure/reasoning, per the Basque First hypothesis?

## Syntheses

- [[generative-model-families-(synth)]] — bird's-eye comparison of all **seven** generative families (autoregressive, VAE, flows, GANs, EBMs, score, diffusion) across sampling / likelihood / quality / stability; organised around the villain $Z$; three-wishes framing, mermaid map, trade-off table, one-line mnemonics; plus a "Beyond CS236" modern-landscape section (flow matching, consistency/distillation, latent diffusion + DiT, diffusion LLMs, tokenised AR image gen, hybrids, SSMs)
