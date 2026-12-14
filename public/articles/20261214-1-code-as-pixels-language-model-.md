---
title: "Code as Pixels: Language Model Programs for Better Image Diffusion"
date: "12/10/2026"
authors: "Hongyang Du, Yunfei Xie, Cheng Wan"
arxivUrl: "https://arxiv.org/abs/2612.17346v1"
tags: "artificial intelligence, research, arxiv"
excerpt: "Recent arXiv paper on AI and Computer Vision"
---


## Summary

Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or attention manipulation, yet entangled latent representations remain hard to control. We argue that precise control belongs instead in explicit pixel space, and introduce Code as Pixels, a training-free framework that guides image diffusion with language model programs. At an intermediate step, we decode the one-step clean latent estimate for a coding agent to inspect and edit pixels, then re-encode and denoise only the modified region. In single-round text-to-image generation, Code as Pixels sets open-source state of the art on six of seven benchmarks, surpassing Qwen-Image and Nano-Banana-Pro overall. Within three refinement rounds, it enables frozen text-to-image models to perform single-turn and drift-free multi-turn editing without fine-tuning, surpassing Nano-Banana-2 and GPT-Image-2. Scaling test-time compute further lifts frozen MiniMax-H3-Image past proprietary Nano-Banana-3. Code as Pixels thus pairs deterministic code for precise control with diffusion for realistic generation and editing.

## Reference

- **ArXiv ID**: 2612.17346v1
- **Link**: [2612.17346v1](https://arxiv.org/abs/2612.17346v1)
- **Authors**: Hongyang Du, Yunfei Xie, Cheng Wan
- **Published**: 12/10/2026

## Categories

cs.CV
