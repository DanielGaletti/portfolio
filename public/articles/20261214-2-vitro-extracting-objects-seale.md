---
title: "VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing"
date: "12/10/2026"
authors: "Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang"
arxivUrl: "https://arxiv.org/abs/2612.17345v1"
tags: "artificial intelligence, research, arxiv"
excerpt: "Recent arXiv paper on AI and Computer Vision"
---


## Summary

Museum specimens sealed in jars of preserving fluid or embedded in resin can only be photographed through their containers, where straight-ray methods bake the refraction into the object. Implicit methods trace refracted rays through a closed container but render at less than one frame per second, while fast Gaussian methods handle only one open water surface or thin glass that does not bend light. We present VITRO, a Gaussian ray tracing method that refracts each ray through a closed container and confines a medium to its interior. With the container, medium, and object kept separate, the object renders alone at 394 FPS, over 4,000x faster than implicit methods. In real captures, however, occluders and reflections leave some directions poorly observed, wrapping the extracted object in a semi-transparent haze that the medium hides until the container is removed. We suppress this haze by adapting two priors to refracted rays: a Refracted Visual Hull (RVH) that marks empty space during training, and a Referenced Iterative Dataset Update (Ref-IDU) that repairs object-only renders with a diffusion model guided by the distorted photographs. On seven objects captured in water-filled containers with pseudo ground truth, VITRO halves the Chamfer distance of the best implicit, Gaussian, or coding-agent baseline (1.96 vs. 3.86 mm). On real specimens, including three jars we imaged, adding RVH and Ref-IDU reduces haze magnitude by about two-thirds, particularly in novel views. Project page: https://sytwu.github.io/VITRO/

## Reference

- **ArXiv ID**: 2612.17345v1
- **Link**: [2612.17345v1](https://arxiv.org/abs/2612.17345v1)
- **Authors**: Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang
- **Published**: 12/10/2026

## Categories

cs.CV
