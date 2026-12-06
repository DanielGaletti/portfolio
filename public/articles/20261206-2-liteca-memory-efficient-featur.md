---
title: "LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration"
date: "12/03/2026"
authors: "Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang"
arxivUrl: "https://arxiv.org/abs/2612.06318v1"
tags: "artificial intelligence, research, arxiv"
excerpt: "Recent arXiv paper on AI and Computer Vision"
---


## Summary

Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: https://samynhn.github.io/LiteCa/

## Reference

- **ArXiv ID**: 2612.06318v1
- **Link**: [2612.06318v1](https://arxiv.org/abs/2612.06318v1)
- **Authors**: Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang
- **Published**: 12/03/2026

## Categories

cs.CV, cs.AI
