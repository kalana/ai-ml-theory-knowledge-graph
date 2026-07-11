---
type: concept
flagged-updated: true
tags: [cs236, diffusion, sampling, applications, generative-models]
created: 2026-07-11
updated: 2026-07-11
sources: ["[[xcs236-ta-notes-score-diffusion-2026-07-11]]"]
---

# Diffusion Inpainting (the replacement method)

Filling a missing region of an image while leaving the known pixels untouched — and a trained [[diffusion-as-hierarchical-vae|diffusion model]] gives it almost for free, with no retraining ([[xcs236-ta-notes-score-diffusion-2026-07-11]]). The idea: at **every step** of the reverse (denoising) process, let the model freely generate content inside the hole, but overwrite everything outside the hole with the original image.

## The mechanism

Run ordinary reverse sampling, but after each denoising step blend two images with a binary mask $m$ (1 = region to regenerate, 0 = keep):

$$x_t \leftarrow m\odot x_t^{\text{gen}} + (1-m)\odot x_t^{\text{orig}}.$$

Plain reading: inside the missing region use the model's freshly denoised sample; outside it, paste the original back in. Because the known surroundings are re-imposed at *every* timestep, the model is repeatedly forced to make its dreamed-in patch stay coherent with the fixed context — over many steps the fill locks seamlessly into the real image around it.

## The one tip that avoids a visible seam

The original pixels you paste back must be **noised to the same timestep** as the diffusion sample you're blending them into. You can't drop clean pixels into a half-noisy image — the noise levels mismatch and leave a hard edge. So at step $t$ you first push the original through the forward marginal $q(x_t\mid x_0)=\mathcal N(\sqrt{\bar\alpha_t}x_0,(1-\bar\alpha_t)I)$ (the same [[diffusion-as-hierarchical-vae|$\bar\alpha_t$]] bookkeeping the sampler already uses), *then* blend. The known region and the generated region are then at matching noise levels, so the composite is seamless.

## The analogy

Two stacked layers in a photo editor with a cut-out mask: the bottom layer is your real photo, the top layer is the model's dreamed-up version, and the mask decides pixel-by-pixel which shows through — dream inside the hole, real photo outside. Flatten, let the model refine one step, re-composite, repeat. Pinning the real surroundings back in every pass is what nudges the patch until it fits.

This is the simplest of a family of guidance-free "reconstruction" applications: the trained score model is a generic prior, and re-imposing known values each step is a lightweight way to condition on partial observations — conceptually adjacent to solving inverse problems with [[diffusion-guidance]].

Related: [[diffusion-as-hierarchical-vae]], [[efficient-diffusion-sampling]], [[diffusion-guidance]], [[denoising-score-matching]].
