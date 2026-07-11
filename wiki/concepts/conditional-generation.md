---
type: concept
flagged-updated: true
tags: [conditional-generation, generative-models, cs236, diffusion, vae, gan]
created: 2026-07-11
updated: 2026-07-11
sources: ["[[conditional-generation-chat-2026-07-11]]"]
---

# Conditional Generation: learning p(x | y)

The paradigm behind every "general-purpose" generative model (Stable Diffusion, DALL·E, Imagen, GPT-image): instead of learning a single distribution over data, learn a **family of distributions indexed by a condition** $y$, all packed into one shared network ([[conditional-generation-chat-2026-07-11]]). This page is the conceptual parent; [[diffusion-guidance]] is the diffusion-specific *how-to-sample-it*.

## Why plain p(x) is category-locked

A [[generative-models|generative model]] $p_\theta(x)$ is always defined *relative to the data it was trained on*. Train only on cat photos and the model learns one specific thing: "how likely is $x$ to belong to my pile of cats." In words: it scores an image by cat-likeness and nothing else. Feed it a hotdog and it returns a tiny number — the same low score it would give TV static — because everything that isn't cat-like gets shoved into the low-probability tail. It has no separate notion of "hotdog-ness".

So training three separate models (one on cats, one on dogs, one on hotdogs) gives you three **unrelated** distributions, each blind to the other two. That's the naive, brittle version — and it is *not* how general-purpose models work.

Terrain picture (reusing the vault's density-as-landscape analogy): a cats-only model carves one landscape whose only low valleys are cat images; a hotdog sits up on the high, unlikely plateau.

## The fix: condition on y

Learn $p(x\mid y)$ instead of $p(x)$ — "how likely is this image *given* a condition $y$", where $y$ is a class label (`cat`/`dog`/`hotdog`), a caption (`a corgi wearing sunglasses`), or any side information.

$$
p(x) \;\xrightarrow{\ \text{one category, brittle}\ }\;
p(x\mid y) \;\xrightarrow{\ y=\text{selector over many}\ }\;
p(x\mid y{=}\text{text}) \;\xrightarrow{\ \text{effectively}\ \infty\ }\; \text{open-ended}.
$$

Plain reading of the ladder: bare $p(x)$ covers one category; $p(x\mid y)$ packs *many* categories into one model with $y$ choosing between them; and when $y$ is natural-language text, the number of addressable categories becomes effectively infinite.

This is a **single** model, trained on the *union* of the data (cats + dogs + hotdogs all together), that learns one joint landscape with a basin for each category. The label $y$ doesn't reshape the landscape — it tells the sampling process which valley to walk into. Train on all three datasets together and the same terrain holds a cat valley, a dog valley, and a hotdog valley; $y=\text{hotdog}$ just steers the walk toward that basin.

## How the network actually reads y

$y$ enters as an **extra input** alongside the noise/latent the network is already working with. The network isn't secretly three networks — it's one network that has learned to read the condition and shape its output accordingly.

- **Class-conditional GAN / diffusion model:** $y$ is a one-hot label turned into a small embedding vector and injected into the generator's / denoiser's layers.
- **Text-to-image model (Stable Diffusion, DALL·E, …):** $y$ is a whole sentence, turned into embeddings by a language model, and the image network **cross-attends** to those embeddings at every denoising step (see [[self-attention]]). This is why `a hotdog wearing sunglasses on a beach` works — $y$ isn't a fixed slot from a list, it's an open-ended *address* into the landscape.

## Why it isn't three models glued together

The valleys aren't independent: they share the same underlying network and the same low-level features — edges, textures, shading, fur-vs-bun. That sharing is exactly why multi-category and text-conditioned models generalise so well: fur texture, eyes, and shadows learned from cats partially transfer to generating dogs, because the internal representations aren't siloed per class. One shared feature stack, many basins carved on top.

## Where this sits across the model families

- **[[variational-autoencoders|VAE]] / [[generative-adversarial-networks|GAN]]:** conditional variants simply concatenate $y$ into the generator/encoder input — cVAE, cGAN. (A cGAN's discriminator can fold in $y$ more principledly than concatenation — see [[projection-discriminator]].)
- **Diffusion:** the basis of **[[diffusion-guidance|classifier-free guidance]]** — train one denoiser both with $y$ and with a null token, then at sampling time push harder along the direction $y$ implies.
- **[[energy-based-models|EBM]] / [[score-based-models|score-based]]:** conditioning means walking downhill (via [[langevin-dynamics|Langevin]]-style sampling, following the [[score-function|score]] as a compass) on the *slice* of the energy landscape selected by $y$, rather than the whole thing.

So there's no need for a separate $p(x)$ per category: one joint model $p(x\mid y)$ trained on the union of the data, with $y$ as the steering wheel, is the actual mechanism behind every general-purpose generative model.

Related: [[diffusion-guidance]], [[generative-models]], [[variational-autoencoders]], [[generative-adversarial-networks]], [[score-based-models]], [[energy-based-models]], [[self-attention]].
