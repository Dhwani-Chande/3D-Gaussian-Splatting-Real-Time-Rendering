# 3D Gaussian Splatting: Real-Time Rendering & Scene Editing

**Team:** Dhwani Auvnish Chande · Trong Gia Hung Nguyen · Nishita Konduru

CS 515 course project · Final report: [`report/3DGS Report.pdf`](report/3DGS%20Report.pdf)

---

## Overview

This project compares three Gaussian Splatting methods for novel view synthesis and 3D scene understanding, on a standard benchmark scene and on a scene we captured ourselves:

| # | Paper | Venue | Key Contribution |
|---|-------|-------|-----------------|
| 1 | [3D Gaussian Splatting](https://arxiv.org/abs/2308.04079) — Kerbl et al. | SIGGRAPH 2023 | Foundational real-time radiance field rendering via explicit 3D Gaussians |
| 2 | [Mip-Splatting](https://arxiv.org/abs/2311.16493) — Yu et al. | CVPR 2024 | Anti-aliasing for 3DGS using 3D smoothing + 2D Mip filters |
| 3 | [Gaussian Grouping](https://arxiv.org/abs/2312.00732) — Ye et al. | ECCV 2024 | Per-Gaussian identity encoding for segmentation, editing, and removal |

All three methods share the same backbone, which makes them well suited to a direct comparison. Each makes a different trade-off: rendering speed (3DGS), quality across rendering scales (Mip-Splatting), and semantic understanding (Gaussian Grouping).

---

## Repository Structure

```
3D-Gaussian-Splatting-Real-Time-Rendering/
├── paper1_3dgs/
│   ├── 3DGS_Final_v2.ipynb       # Colab notebook for Papers 1 & 2 (garden + own scene)
│   ├── README.md
│   └── src/                      # train.py, render.py from the official 3DGS repo (unmodified, Inria licence)
├── paper2_mip_splatting/
│   ├── notebooks/3DGS_Final_v2.ipynb   # same notebook as in paper1_3dgs/
│   └── README.md
├── paper3_gaussian_grouping/
│   ├── GaussianGrouping_Final.ipynb    # placeholder: the notebook was not saved to this repository
│   └── README.md
├── own_data/
│   ├── README.md                 # capture and processing notes for the desk scene
│   └── my_scene/                 # COLMAP dense-reconstruction scripts
├── results/                      # folder layout only; renders are kept on Google Drive
└── report/
    └── 3DGS Report.pdf           # final report
```

Trained models, renders, videos and `.splat` exports are not in the repository because of their size; the notebook writes them to Google Drive (`MyDrive/CS515_Project/`).

---

## Methods

### Paper 1 — 3D Gaussian Splatting (3DGS)
Represents a scene as a set of explicit 3D Gaussians, each with a learnable position, covariance, opacity and spherical-harmonic color. Training uses differentiable tile-based rasterization and adaptive density control to add and remove Gaussians. It renders in real time at quality competitive with NeRF-based methods, and trains in minutes rather than hours.

### Paper 2 — Mip-Splatting
Addresses aliasing in vanilla 3DGS when rendering at resolutions or camera distances not seen during training. The paper introduces a 3D smoothing filter that limits Gaussian size relative to the camera's sampling rate, and a 2D Mip filter that replaces the dilation used during rasterization.

**How we ran it:** our Mip-Splatting runs use the official 3DGS repository ([graphdeco-inria/gaussian-splatting](https://github.com/graphdeco-inria/gaussian-splatting)) with its `--antialiasing` flag (that repository's built-in implementation of Mip-Splatting's anti-aliasing) at train and render time, not the separate [autonomousvision/mip-splatting](https://github.com/autonomousvision/mip-splatting) codebase. Both methods therefore share exactly the same code, data and settings apart from that flag.

### Paper 3 — Gaussian Grouping
Extends 3DGS with a 16-dimensional learnable identity vector per Gaussian, supervised by 2D masks from the Segment Anything Model (SAM) that DEVA tracks across frames for consistent identities. This lifts SAM's 2D knowledge into 3D and enables object segmentation, removal, recoloring and recomposition without retraining the renderer. Holes left by removal are filled with LaMa inpainting.

---

## Compute Environment

| | Papers 1 & 2 | Paper 3 |
|---|---|---|
| Platform | Google Colab, **NVIDIA A100** (High RAM) | Google Colab Pro, T4 (per the report) |
| Framework | PyTorch 2.10 + CUDA 12.8 | Official Gaussian Grouping environment |
| Code | Official 3DGS repo at commit `54c035f` | [lkeab/gaussian-grouping](https://github.com/lkeab/gaussian-grouping) |
| Extra tools | COLMAP (own scene), FFmpeg | SAM, DEVA, LaMa |

---

## Data

- **Benchmark:** the MipNeRF360 **garden** scene (downloaded in the notebook from the official `360_v2.zip`).
- **Own scene:** a desk with a MacBook, a water bottle and earphones, filmed on an iPhone. We extracted **178 frames** at 2 fps, then ran COLMAP SIFT feature extraction (single OPENCV camera), sequential matching and the mapper, followed by the 3DGS `convert.py --skip_matching` undistortion step. See [`own_data/README.md`](own_data/README.md).

---

## Results

### Quantitative (MipNeRF360 garden)

| Method | Iterations | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|--------|---:|--------:|--------:|--------:|
| 3DGS | 7,000 | 21.13 | 0.7016 | 0.2439 |
| Mip-Splatting (`--antialiasing`) | 7,000 | **28.09** | **0.8957** | **0.0877** |

**How these were measured:** both models were trained for 7,000 iterations at full resolution (`-r 1`, `--eval` split) and evaluated with the 3DGS `metrics.py` on the 24 held-out test views **rendered at 1/8 resolution** (`-r 8`). This tests generalization to a much lower rendering scale than training, which is exactly where vanilla 3DGS aliases and Mip-Splatting is designed to help. The gap is therefore much larger than at the training scale, where the two methods look visually comparable (report, Fig. 1). The numbers are also from 7k iterations rather than the usual 30k, so they are lower than those published in the papers.

### Qualitative

- **Garden:** at training scale the methods look the same; at reduced scales 3DGS shows aliasing on foliage, the table and edges, which Mip-Splatting suppresses (report, Figs. 1–2).
- **Own desk scene** (both methods, 10,000 iterations): Mip-Splatting gives cleaner edges, especially on the MacBook's flat surface and the earphone wire (report, Figs. 3–4).
- **Gaussian Grouping on the desk scene:** recoloring the laptop worked and kept the Apple logo as a separate instance; removal left gaps at the laptop's edges, which were under-observed from the mostly top-down capture, and LaMa filled the desk plausibly. In one failure case SAM treated the water bottle's shadow as a separate object, leaving a patch un-recolored (report, Figs. 5–9).

Renders were also exported as videos and as `.splat` files for viewing in the [SuperSplat editor](https://playcanvas.com/supersplat/editor).

---

## Reproducing Papers 1 & 2

Open [`paper1_3dgs/3DGS_Final_v2.ipynb`](paper1_3dgs/3DGS_Final_v2.ipynb) in Google Colab with a GPU runtime and run the cells in order. The notebook:

1. mounts Google Drive and creates `MyDrive/CS515_Project/`;
2. clones the official 3DGS repository and builds its CUDA extensions;
3. downloads the MipNeRF360 garden scene (about 11 GB);
4. trains 3DGS and Mip-Splatting (`--antialiasing`), renders the test views at 1/2, 1/4 and 1/8 resolution and computes the metrics;
5. for your own scene, extracts frames from `video.MOV`, runs COLMAP, trains both methods and renders comparisons.

Set `RESOLUTION` to 1 on an A100, 2 on an L4/V100 or 4 on a T4.

For Gaussian Grouping, follow the setup in the [official repository](https://github.com/lkeab/gaussian-grouping).

---

## Contributions

| Member | Contributions |
|--------|--------------|
| Dhwani Auvnish Chande | Papers 1 & 2 implementation, own-data capture and pipeline, Mip-Splatting report section |
| Trong Gia Hung Nguyen | Paper 3 (Gaussian Grouping) implementation |
| Nishita Konduru | Report writing |

---

## References

- Kerbl et al., *3D Gaussian Splatting for Real-Time Radiance Field Rendering*, SIGGRAPH 2023
- Yu et al., *Mip-Splatting: Alias-free 3D Gaussian Splatting*, CVPR 2024
- Ye et al., *Gaussian Grouping: Segment and Edit Anything in 3D Scenes*, ECCV 2024

`paper1_3dgs/src/train.py` and `render.py` are copied unmodified from the official 3D Gaussian Splatting repository and are © 2023 Inria, GRAPHDECO research group, licensed for non-commercial research and evaluation use only ([licence](https://github.com/graphdeco-inria/gaussian-splatting/blob/main/LICENSE.md)).
