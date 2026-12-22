# Own Data — Capture & Processing

A self-captured scene used to test all three methods beyond the standard benchmark.

**Scene:** a desk with a MacBook, a water bottle and earphones
**Capture device:** iPhone video (`video.MOV`, landscape)
**Pipeline:** iPhone video → frame extraction → COLMAP (sparse) → undistortion → Gaussian Splatting training

---

## Folder Structure

```
own_data/
├── README.md                       # This file
└── my_scene/
    ├── run-colmap-photometric.sh   # COLMAP dense reconstruction + meshing (photometric), not used for training
    └── run-colmap-geometric.sh     # COLMAP dense reconstruction + meshing (geometric), not used for training
```

> The raw video (570 MB), extracted frames and COLMAP outputs are not in this repository because of their size. The notebook keeps them on Google Drive under `MyDrive/CS515_Project/datasets/own_data/my_scene/`.

---

## Processing Pipeline

These are the steps the notebook ([`../paper1_3dgs/3DGS_Final_v2.ipynb`](../paper1_3dgs/3DGS_Final_v2.ipynb), cells 13a–13d) ran.

### Step 1 — Extract frames

```bash
ffmpeg -i video.MOV -vf "fps=2" -q:v 1 input/frame_%04d.jpg
```

This gave **178 frames**.

### Step 2 — Run COLMAP (sparse reconstruction)

```bash
# run inside <my_scene_dir>, with the frames in input/
mkdir -p distorted/sparse
colmap feature_extractor --database_path distorted/database.db --image_path input \
    --ImageReader.camera_model OPENCV --ImageReader.single_camera 1
colmap sequential_matcher --database_path distorted/database.db --SequentialMatching.overlap 10
colmap mapper --database_path distorted/database.db --image_path input --output_path distorted/sparse
```

Sequential matching suits video, since consecutive frames overlap. The reconstruction registered all 178 images, with 156,195 points. The `distorted/` layout is what `convert.py --skip_matching` expects in the next step.

### Step 3 — Undistort images

Run the official 3DGS `convert.py`, skipping the matching that Step 2 already did:

```bash
python convert.py -s <my_scene_dir> --skip_matching
```

### Step 4 — Train

Both methods are trained for 10,000 iterations:

```bash
# 3DGS
python train.py -s <my_scene_dir> -m <model_dir> --iterations 10000 -r 1

# Mip-Splatting
python train.py -s <my_scene_dir> -m <model_dir> --iterations 10000 -r 1 --antialiasing
```

For Gaussian Grouping on this scene, see [`../paper3_gaussian_grouping/README.md`](../paper3_gaussian_grouping/README.md).

### About the scripts in `my_scene/`

`run-colmap-photometric.sh` and `run-colmap-geometric.sh` run COLMAP's **dense** reconstruction (`patch_match_stereo`, `stereo_fusion`) and build Poisson and Delaunay meshes. They expect an existing undistorted COLMAP workspace and need `$COLMAP_EXE_PATH` set. Gaussian Splatting only needs the sparse reconstruction from Steps 2–3, so these scripts are not part of the training pipeline.

---

## Capture Tips

- Walk slowly around the object in a circular path (30–60 seconds).
- Keep the object centered throughout.
- Use even lighting and avoid harsh shadows (a shadow caused the Gaussian Grouping failure case).
- Aim for about 70% overlap between consecutive frames.
- Cover the object from several heights, not just from above; under-observed sides are hard to reconstruct and edit.
- Avoid reflective or transparent surfaces and moving objects.
