<div align="center">

<h2>PoseSpecGS</h2>
<h3>Pose-Aligned Multimodal Gaussian Splatting<br>with Spectrum-Response Rendering</h3>

[Tao Cheng](https://academic.tao-cheng.cc/)<sup>&#42;</sup>, [Xingxuan Li](https://github.com/Leo11-strive)<sup>&#42;</sup>, [Yuanhang Lei](https://github.com/huahuo359)<sup>‡</sup>, Weiran Shi,<br>
Minghao Feng, [Zesong Yang](https://github.com/YZsZY), [Hujun Bao](http://www.cad.zju.edu.cn/home/bao/), [Zhaopeng Cui](https://zhpcui.github.io/)<sup>†</sup>

State Key Laboratory of CAD&CG, Zhejiang University

<sup>&#42;</sup> Equal contribution &nbsp; · &nbsp; <sup>‡</sup> Project lead &nbsp; · &nbsp; <sup>†</sup> Corresponding author

[![Project Page](https://img.shields.io/badge/Project_Page-PoseSpecGS-2563eb?style=flat-square)](https://zju3dv.github.io/PoseSpecGS/)
[![Video](https://img.shields.io/badge/Video-Overview-ef4444?style=flat-square&logo=youtube&logoColor=white)](https://zju3dv.github.io/PoseSpecGS/#video)
[![arXiv](https://img.shields.io/badge/arXiv-2612.22300-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.22300)
![Hugging Face Papers coming soon](https://img.shields.io/badge/HF-Coming_Soon-lightgrey?style=flat-square&logo=huggingface "Hugging Face Papers")
[![Code coming soon](https://img.shields.io/badge/Code-Coming_Soon-lightgrey?style=flat-square)](https://github.com/zju3dv/PoseSpecGS#code)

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

```bibtex
@misc{cheng2026posespecgsposealignedmultimodalgaussian,
  title={{PoseSpecGS}: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering},
  author={Tao Cheng and Xingxuan Li and Yuanhang Lei and Weiran Shi and Minghao Feng and Zesong Yang and Hujun Bao and Zhaopeng Cui},
  year={2026},
  eprint={2612.22300},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2612.22300},
}
```
