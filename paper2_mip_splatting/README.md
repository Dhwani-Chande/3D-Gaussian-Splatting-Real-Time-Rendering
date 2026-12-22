# Paper 2 — Mip-Splatting

**Paper:** Yu et al., *Mip-Splatting: Alias-free 3D Gaussian Splatting*, CVPR 2024 (Best Student Paper)
**Paper's repo:** https://github.com/autonomousvision/mip-splatting

---

## How we ran it

We did **not** use the paper's own repository. The official 3D Gaussian Splatting repository ([graphdeco-inria/gaussian-splatting](https://github.com/graphdeco-inria/gaussian-splatting)) has added "the EWA Filter from Mip Splatting", which is switched on with the `--antialiasing` flag. We ran that, so 3DGS and Mip-Splatting share exactly the same code, data and settings, and the only difference is this one flag.

Setup is therefore the same as for Paper 1: see [`../paper1_3dgs/README.md`](../paper1_3dgs/README.md). Everything runs in the shared notebook, [`notebooks/3DGS_Final_v2.ipynb`](notebooks/3DGS_Final_v2.ipynb), on a Colab A100.

---

## Training

```bash
# Mip-Splatting (anti-aliasing on)
python train.py -s <garden_dir> -m <model_dir> --iterations 7000 -r 1 --antialiasing --eval

# Vanilla 3DGS baseline, identical apart from the flag
python train.py -s <garden_dir> -m <model_dir> --iterations 7000 -r 1 --eval
```

---

## Rendering

Pass `--antialiasing` when rendering too. To test robustness to rendering scales not seen in training, render the test views at lower resolutions:

```bash
python render.py -m <model_dir> -s <garden_dir> --iteration 7000 -r 8 --antialiasing --skip_train --quiet
```

The notebook renders at 1/2, 1/4 and 1/8 resolution.

---

## Evaluation

```bash
python metrics.py -m <model_dir>
```

The reported metrics are for the 1/8-resolution renders; see the main [README](../README.md#results).

---

## Folder Contents

```
paper2_mip_splatting/
├── README.md               # This file
└── notebooks/
    └── 3DGS_Final_v2.ipynb # Identical copy of ../paper1_3dgs/3DGS_Final_v2.ipynb (covers Papers 1 & 2)
```

---

## Notes

- The paper introduces two filters: a **3D smoothing filter** that limits each Gaussian's size to the camera's sampling rate, and a **2D Mip filter** that replaces the dilation used in the vanilla 3DGS rasterizer.
- The official 3DGS README describes its `--antialiasing` option only as "the EWA Filter from Mip Splatting", without saying whether it includes both filters, so our runs may not reproduce the full method.
- The quality gap over 3DGS grows as the rendering scale moves further from the training scale.
