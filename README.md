<div align="center">

<h2>PoseSpecGS</h2>
<h3>Pose-Aligned Multimodal Gaussian Splatting<br>with Spectrum-Response Rendering</h3>

[Tao Cheng](https://academic.tao-cheng.cc/)<sup>*</sup>, [Xingxuan Li](https://github.com/Leo11-strive)<sup>*</sup>, [Yuanhang Lei](https://github.com/huahuo359)<sup>‡</sup>, Weiran Shi,<br>
Minghao Feng, [Zesong Yang](https://github.com/YZsZY), [Hujun Bao](http://www.cad.zju.edu.cn/home/bao/), [Zhaopeng Cui](https://zhpcui.github.io/)<sup>†</sup>

State Key Laboratory of CAD&CG, Zhejiang University

<sup>*</sup> Equal contribution &nbsp; · &nbsp; <sup>‡</sup> Project lead &nbsp; · &nbsp; <sup>†</sup> Corresponding author

[![Project Page](https://img.shields.io/badge/Project_Page-PoseSpecGS-2563eb?style=flat-square)](https://zju3dv.github.io/PoseSpecGS/)
[![Video](https://img.shields.io/badge/Video-Overview-ef4444?style=flat-square&logo=youtube&logoColor=white)](https://zju3dv.github.io/PoseSpecGS/#video)
![Paper](https://img.shields.io/badge/Paper-Coming_Soon-lightgrey?style=flat-square)
![Code](https://img.shields.io/badge/Code-Coming_Soon-lightgrey?style=flat-square)

[Overview](#overview) · [Method](#method) · [Results](#results) · [Code](#code) · [Citation](#citation)

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/Leo11-strive/open_access_assets/main/PoseSpecGS/images/teaser.webp" alt="PoseSpecGS synthesizes novel views across RGB, near-infrared, multispectral, and monochrome modalities." width="100%">
</p>

<a name="overview"></a>

## ✨ Overview

PoseSpecGS reconstructs a shared 3D Gaussian scene from multimodal observations and synthesizes novel views across RGB, monochrome, near-infrared, and multispectral modalities.

The framework combines **Spectrum-Response Rendering** with **Cross-Modal Alignment** to address modality-dependent appearance and camera pose inaccuracies. It does not require synchronized frame correspondences or known cross-sensor extrinsics. The representation also supports time-conditioned reconstruction and cross-scene transfer under RGB-only supervision.

<a name="method"></a>

## 🔬 Method

<p align="center">
  <img src="https://raw.githubusercontent.com/Leo11-strive/open_access_assets/main/PoseSpecGS/images/pipeline.webp" alt="PoseSpecGS pipeline: cross-modal alignment, shared spectral features, and spectrum-response rendering." width="100%">
</p>

- **Cross-Modal Alignment** registers auxiliary-modality cameras to an RGB structure-from-motion backbone and jointly refines their poses and scene parameters.
- **Shared spectral scene representation** encodes geometry and learned spectral features using anchor-based 3D Gaussians.
- **Spectrum-Response Rendering** maps alpha-composited spectral features to modality-specific observations through compact learned response operators.

<a name="results"></a>

## 🎬 Results

The [project page](https://zju3dv.github.io/PoseSpecGS/) includes multimodal novel-view synthesis, time-varying RGB–thermal reconstruction, cross-scene transfer, and few-shot near-infrared adaptation.

[▶ Watch the overview video](https://zju3dv.github.io/PoseSpecGS/#video)

<a name="code"></a>

## 💻 Code

Code and setup instructions are coming soon. Please check back for updates.

<a name="citation"></a>

## 📝 Citation

The paper and citation information are coming soon.
