# Paper 1 — 3D Gaussian Splatting

**Paper:** Kerbl et al., *3D Gaussian Splatting for Real-Time Radiance Field Rendering*, SIGGRAPH 2023
**Official repo:** https://github.com/graphdeco-inria/gaussian-splatting

---

## How we ran it

Everything runs in [`3DGS_Final_v2.ipynb`](3DGS_Final_v2.ipynb) on Google Colab with an **NVIDIA A100** (High RAM), PyTorch 2.10 and CUDA 12.8. The same notebook also runs Paper 2 (Mip-Splatting).

The notebook clones the official repository into Colab and builds its CUDA extensions there, instead of using the repo's conda environment:

```bash
git clone https://github.com/graphdeco-inria/gaussian-splatting --recursive
cd gaussian-splatting
pip install submodules/diff-gaussian-rasterization
pip install submodules/simple-knn
pip install plyfile tqdm
```

---

## Training

MipNeRF360 **garden** scene, 7,000 iterations, full resolution, with the MipNeRF360-style train/test split:

```bash
python train.py -s <garden_dir> -m <model_dir> --iterations 7000 -r 1 --eval
```

Use `-r 2` on an L4/V100 or `-r 4` on a T4 to fit in GPU memory.

Output: `<model_dir>/point_cloud/iteration_7000/point_cloud.ply`, the trained Gaussian model.

---

## Rendering

The test views are rendered at 1/2, 1/4 and 1/8 resolution:

```bash
python render.py -m <model_dir> -s <garden_dir> --iteration 7000 -r 8 --skip_train --quiet
```

---

## Evaluation

```bash
python metrics.py -m <model_dir>
```

This reports PSNR, SSIM and LPIPS on the 24 test views. It scores the most recent renders, which in the notebook are the 1/8-resolution ones, so the reported numbers measure quality at 1/8 scale. See the main [README](../README.md#results) for the results.

---

## Folder Contents

```
paper1_3dgs/
├── README.md             # This file
├── 3DGS_Final_v2.ipynb   # Training, rendering and evaluation for Papers 1 & 2 (garden + own scene)
└── src/
    ├── train.py          # Copied unmodified from the official repo
    └── render.py         # Copied unmodified from the official repo
```

`src/train.py` and `src/render.py` are © 2023 Inria, GRAPHDECO research group, licensed for non-commercial research and evaluation use only ([licence](https://github.com/graphdeco-inria/gaussian-splatting/blob/main/LICENSE.md)). The notebook runs the scripts from its own clone of the repository, not these copies.

---

## Notes

- Adaptive density control is the core training mechanism: Gaussians are added where gradients are large and pruned when opacity falls below a threshold.
- The tile-based rasterizer is compiled as a CUDA extension, so a GPU is required.
- Our results use 7,000 iterations rather than the default 30,000, so they are lower than the numbers in the paper.
