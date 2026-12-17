<div align="center">

<h2>PoseSpecGS</h2>
<h3>Pose-Aligned Multimodal Gaussian Splatting<br>with Spectrum-Response Rendering</h3>

[Tao Cheng](https://academic.tao-cheng.cc/)<sup>&#42;</sup>, [Xingxuan Li](https://github.com/Leo11-strive)<sup>&#42;</sup>, [Yuanhang Lei](https://github.com/huahuo359)<sup>‡</sup>, Weiran Shi,<br>
Minghao Feng, [Zesong Yang](https://github.com/YZsZY), [Hujun Bao](http://www.cad.zju.edu.cn/home/bao/), [Zhaopeng Cui](https://zhpcui.github.io/)<sup>†</sup>

State Key Laboratory of CAD&CG, Zhejiang University

<sup>&#42;</sup> Equal contribution &nbsp; · &nbsp; <sup>‡</sup> Project lead &nbsp; · &nbsp; <sup>†</sup> Corresponding author

[![Project Page](https://img.shields.io/badge/Project_Page-PoseSpecGS-2563eb?style=flat-square)](https://zju3dv.github.io/PoseSpecGS/)
[![Overview video](https://img.shields.io/badge/%E2%96%B6_Video-Overview-ef4444?style=flat-square)](https://zju3dv.github.io/PoseSpecGS/#video)
[![arXiv](https://img.shields.io/badge/arXiv-2612.22300-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.22300)
[![HF Papers](https://img.shields.io/badge/HF-2612.22300-FFD21E?style=flat-square&logo=huggingface)](https://huggingface.co/papers/2612.22300 "Hugging Face Papers")
[![Code coming soon](https://img.shields.io/badge/Code-Coming_Soon-lightgrey?style=flat-square)](https://github.com/zju3dv/PoseSpecGS#code)

[Overview](#overview) · [Method](#method) · [Results](#results) · [Code](#code) · [Citation](#citation)

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/Leo11-strive/open_access_assets/main/PoseSpecGS/images/teaser.webp" alt="PoseSpecGS synthesizes novel views across RGB, near-infrared, multispectral, and monochrome modalities." width="100%">
</p>

<a name="overview"></a>

## ✨ Overview

PoseSpecGS reconstructs a shared 3D Gaussian scene from overlapping images captured by different sensors.
It requires calibrated camera intrinsics but works without known cross-sensor extrinsics or synchronized frames.
It renders novel views across modalities and can model thermal appearance over time.
After multimodal pretraining, PoseSpecGS can synthesize monochrome, near-infrared, and multispectral views of a new scene using only RGB supervision.

<a name="method"></a>

## 🔬 Method

<p align="center">
  <img src="https://raw.githubusercontent.com/Leo11-strive/open_access_assets/main/PoseSpecGS/images/pipeline.webp" alt="PoseSpecGS pipeline: cross-modal alignment, shared spectral features, and spectrum-response rendering." width="100%">
</p>

- **Cross-Modal Alignment** registers auxiliary cameras to an RGB reconstruction and uses RGB-guided reprojection to jointly refine their poses and the scene.
- **Latent Spectral Scene Representation** shares Gaussian geometry and spectral features across reflected-light modalities. The thermal branch shares the RGB anchors and base geometry but learns separate features.
- **Spectrum-Response Rendering** first alpha-composites spectral features into a feature image, then applies a compact response operator for each output channel.

<a name="results"></a>

## 🎬 Results

[Visual comparisons](https://zju3dv.github.io/PoseSpecGS/#results) · [Overview video](https://zju3dv.github.io/PoseSpecGS/#video) · [Full paper](https://arxiv.org/abs/2612.22300)

### MMS-DATA · Mean PSNR (dB) ↑

Across 32 scenes, PoseSpecGS achieves the highest mean PSNR in each of the five modality groups ([Table 4](https://arxiv.org/pdf/2612.22300#page=8)).
Here, PoseSpecGS refines auxiliary camera poses while the baselines use dataset-provided poses.

| Method | RGB | Mono | NIR | Polar | MS |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Scaffold-GS (per modality) | 28.64 | 26.88 | 28.06 | 25.60 | 27.32 |
| MS-Splatting | 22.81 | 18.24 | 18.75 | 19.08 | 18.94 |
| X-NeRF | 25.73 | N/A | 26.97 | N/A | 23.63 |
| MMS | 32.34 | 32.43 | 33.81 | 29.79 | 30.05 |
| **PoseSpecGS** | **34.54** | **32.61** | **34.01** | **32.12** | **32.51** |

### Additional comparisons

<details>
<summary><strong>RGBT-Scenes</strong> · +1.95 dB in thermal PSNR over PhysIR-Splat</summary>

Across 10 scenes, PoseSpecGS improves mean thermal PSNR by **1.95 dB** over PhysIR-Splat and mean RGB PSNR by **0.41 dB** over MMOne ([Tables 1–2](https://arxiv.org/pdf/2612.22300#page=6)).

| Method | RGB<br>PSNR ↑ | RGB<br>SSIM ↑ | RGB<br>LPIPS ↓ | Thermal<br>PSNR ↑ | Thermal<br>SSIM ↑ | Thermal<br>LPIPS ↓ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 3DGS | 23.46 | 0.827 | 0.214 | 24.13 | 0.860 | 0.207 |
| ThermalGaussian | 24.38 | 0.846 | 0.204 | 25.51 | 0.879 | 0.172 |
| MMOne | 24.89 | 0.854 | 0.209 | 25.89 | 0.890 | 0.176 |
| PhysIR-Splat | 24.18 | 0.838 | 0.198 | 26.30 | 0.892 | 0.095 |
| **PoseSpecGS** | **25.30** | **0.862** | **0.160** | **28.25** | **0.923** | **0.074** |

</details>

<details>
<summary><strong>MS-Splatting</strong> · 26.52 dB in 30K iterations</summary>

PoseSpecGS reaches **26.52 dB** in 30K iterations, compared with 25.65 dB in 120K iterations for MS-Splatting.
PSNR and SSIM cover all channels ([Table 5](https://arxiv.org/pdf/2612.22300#page=9)).

| Method | PSNR ↑ | SSIM ↑ | SAM ↓ | SCM ↑ | SID ↓ | Iterations ↓ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 3DGS (per modality) | 23.62 | 0.721 | 0.146 | 0.812 | 0.044 | 30K × 5 |
| ThermalGaussian (MS) | 24.18 | 0.718 | 0.127 | 0.843 | 0.035 | 120K |
| TIMS | 24.99 | 0.755 | 0.116 | 0.860 | 0.031 | 120K |
| FeatSplat (MS) | 25.20 | 0.766 | 0.114 | 0.879 | 0.026 | 120K |
| MS-Splatting | 25.65 | 0.763 | 0.109 | 0.888 | 0.024 | 120K |
| **PoseSpecGS** | **26.52** | **0.798** | **0.094** | **0.902** | **0.017** | **30K** |

</details>

<details>
<summary><strong>RHD</strong> · +2.33 dB in thermal PSNR over ETGS</summary>

For time-varying thermal views, PoseSpecGS improves mean PSNR by **2.33 dB** over ETGS across 10 scenes ([Table 7](https://arxiv.org/pdf/2612.22300#page=9)).
We use the dataset camera poses without refinement.

| Method | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
| :--- | ---: | ---: | ---: |
| 3DGS | 32.16 | 0.978 | 0.078 |
| Mip-Splatting | 31.51 | 0.976 | 0.085 |
| Thermal3D-GS | 34.68 | 0.983 | 0.072 |
| 4DGS | 33.94 | 0.972 | 0.076 |
| NTR-Gaussian | 34.96 | 0.981 | 0.089 |
| ETGS | 40.68 | 0.989 | 0.050 |
| **PoseSpecGS** | **43.01** | **0.992** | **0.038** |

</details>

<details>
<summary><strong>RGB-only cross-scene transfer</strong> · Higher PSNR than SPoILeR in 3 of 4 modalities</summary>

After pretraining on RGB, Mono, NIR, and MS images from 27 MMS-DATA scenes, we fit each of the 5 held-out scenes using only RGB images.
Camera poses, shared decoders, and response operators stay fixed.
[Table 10](https://arxiv.org/pdf/2612.22300#page=10) compares our results with the numbers reported by SPoILeR.

| Metric | Method | RGB | Mono | NIR | MS |
| :--- | :--- | ---: | ---: | ---: | ---: |
| PSNR ↑ | SPoILeR | 30.07 | 25.78 | 26.55 | **25.45** |
| PSNR ↑ | **PoseSpecGS** | **31.66** | **26.55** | **27.25** | 25.17 |
| SSIM ↑ | SPoILeR | N/A | 0.880 | 0.870 | N/A |
| SSIM ↑ | **PoseSpecGS** | N/A | **0.889** | **0.905** | N/A |

</details>

<a name="code"></a>

## 💻 Code

Code and training instructions will be released soon.

<a name="citation"></a>

## 📝 Citation

The paper and citation information are coming soon.
