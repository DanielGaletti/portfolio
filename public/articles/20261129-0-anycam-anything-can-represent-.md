---
title: "AnyCam: Anything Can Represent Camera for Video Generation"
date: "11/25/2026"
authors: "Weijie Lyu, Zhixin Shu, Yuntian Ke"
arxivUrl: "https://arxiv.org/abs/2611.34944v1"
tags: "artificial intelligence, research, arxiv"
excerpt: "Recent arXiv paper on AI and Computer Vision"
---


## Summary

Camera-controlled video generation re-renders a video along a target camera trajectory, yet moving the camera around an object, the most natural way to change the viewpoint of an object-centric scene, remains difficult. Existing methods condition either on camera parameters, which are scale-ambiguous in monocular video, or on explicit geometry such as warped point clouds or depth, which breaks down under large viewpoint changes. We present AnyCam, a method that represents the camera with an anchor object in the scene: we reconstruct it in 3D and render it along the target trajectory, a camera signal that is scale-aware, view-complete and easy to specify relative to the object. A video diffusion model transfers the content and dynamics of the source video to the new viewpoint. Its H-Concat layout aligns source and target frames in time, so the model can be distilled into AnyCam-AR, a streaming few-step generator for on-the-fly camera control. Both models are trained on paired videos with pixel-aligned anchor renderings from multi-camera videos and static-scene captures. Experiments on diverse datasets and trajectories show that AnyCam performs favorably against camera-controlled video generation and 3D reconstruction methods in camera control and visual quality.

## Reference

- **ArXiv ID**: 2611.34944v1
- **Link**: [2611.34944v1](https://arxiv.org/abs/2611.34944v1)
- **Authors**: Weijie Lyu, Zhixin Shu, Yuntian Ke
- **Published**: 11/25/2026

## Categories

cs.CV
