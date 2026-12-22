# Paper 3 — Gaussian Grouping

**Paper:** Ye et al., *Gaussian Grouping: Segment and Edit Anything in 3D Scenes*, ECCV 2024
**Official repo:** https://github.com/lkeab/gaussian-grouping

---

## How we ran it

We ran the official code on our own desk scene (a MacBook, a water bottle and earphones; see [`../own_data/README.md`](../own_data/README.md)) on Google Colab Pro with a T4 GPU. The results are described in the final report ([`../report/3DGS Report.pdf`](../report/3DGS%20Report.pdf), Section 4.4 and Figures 5–9).

> The notebook for this part, `GaussianGrouping_Final.ipynb`, is an empty placeholder in this repository; the notebook we actually ran was not saved here.

---

## Setup

Follow the official repository's installation guide. Mask generation also needs a [DEVA](https://github.com/hkchengrex/Tracking-Anything-with-DEVA) environment and checkpoints, and inpainting needs [LaMa](https://github.com/advimman/lama) with the `big-lama` model.

---

## Pipeline

The commands below are the official repository's scripts, as given in its [training](https://github.com/lkeab/gaussian-grouping/blob/main/docs/train.md) and [editing](https://github.com/lkeab/gaussian-grouping/blob/main/docs/edit_removal_inpaint.md) docs. Replace `<scene>` with your dataset folder, and see those docs for the meaning of the last argument.

**1. Camera poses** (COLMAP, images in `<scene>/input/`)

```bash
python convert.py -s <scene>
```

**2. Identity masks:** SAM segments every frame, and DEVA tracks the masks across frames so each object keeps one ID.

```bash
bash script/prepare_pseudo_label.sh <scene> 1
```

**3. Training with identity encoding:** each Gaussian learns a 16-dimensional identity vector, supervised by the masks.

```bash
bash script/train.sh <scene> 1
```

**4. Object removal:** choose the object ID(s) to remove in a JSON config.

```bash
bash script/edit_object_removal.sh output/<scene> config/object_removal/<scene>.json
```

**5. Inpainting:** fill the hole left by removal with LaMa.

```bash
bash script/edit_object_inpaint.sh output/<scene> config/object_inpaint/<scene>.json
```

The official docs have no recoloring script; the recoloring result (report, Fig. 6) comes from editing the Gaussians identified as the laptop. Since our notebook was not saved, the exact code for that step is not in this repository.

---

## Results on our desk scene

- **Recoloring** the laptop red worked, and the Apple logo stayed unchanged as a separate instance.
- **Removal** left the laptop's side edges behind, because most frames were filmed from above; LaMa still filled in the desk plausibly.
- **Failure case:** SAM treated the water bottle's shadow as a separate object overlapping the laptop, which left a patch un-recolored.

---

## Folder Contents

```
paper3_gaussian_grouping/
├── README.md                    # This file
└── GaussianGrouping_Final.ipynb # Empty placeholder
```

---

## Notes

- SAM and DEVA are used only to make the training masks, not at render time, so rendering stays fast.
- An identity encoding of 16 dimensions works well for typical scenes, according to the paper.
- Removal and editing quality depends on capture coverage: parts of an object seen from few viewpoints are hard to separate.
