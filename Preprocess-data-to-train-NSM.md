# Dataset Preprocessing to train NSM 

---

## Step 1 — Organize the Training Dataset

Prepare a dataset containing two folders:

```
dataset/
├── meshes/
└── landmarks/
```

Mesh and landmark filenames should be identical except for their file extensions.

Example:

```
meshes/
    specimen01.ply
    specimen02.ply

landmarks/
    specimen01.mrk.json
    specimen02.mrk.json
```
**Notes** 
1) Landmarks are used for aligning and scaling models before training. Although NSM has built-in align and scale functions, for complex morphologies, we found performance gains from landmark-based aligning and scaling.   
2) These steps assume all training meshes have landmarks applied. If only some of your meshes have landmarks, use MorphoWeave in 3D Slicer ([MorphoWeave Tutorial](https://github.com/agporto/SlicerMorphoWeave/tree/main/tutorial)) to automate the rest, then return to this tutorial. 

---

## Step 2 — Build the Atlas

Open **3D Slicer** and navigate to:

```
MORPHOWEAVE → BUILDER
```

Configure the following parameters:

| Parameter | Value |
|---|---|
| Normalize scale | `True` |
| Override landmark↔mesh coordinate check | `False` |
| Warp method | `TPS` |
| Sampling radius (% of diagonal) | `4` |
| Expected points | `2000–4000` |
| Output directory | `atlas_out/` |
Adjust `Sampling Radius` and press `Preview Point Count` until the count is between 2000-4000. Higher point counts will be more precise, but computationally intensive. Adjust according to your needs and hardware.

Click **Create Atlas from Inputs**, then click **Run**.

<p align="center">
<img src="https://github.com/3D-fossils-Haag/nsm/blob/main/images/a.png" width="600">
</p>

---

## Step 3 — Verify MorphoWeave Outputs

After the atlas finishes, the output directory will contain a timestamped folder similar to:

```
atlas_out/
└── 2026_02-10_11_42_58/
    ├── alignedModels/
    ├── alignedLMs/
    ├── atlas/
    └── population_correspondences/
```

The generated folders contain:

| Folder | Description |
|---|---|
| `alignedModels/` | Aligned, scale-normalized meshes |
| `alignedLMs/` | Aligned, scale-normalized original landmark dataset |
| `atlas/` | Statistical shape model used for alignment and sparse-to-dense correspondence mapping |
| `population_correspondences/` | Dense correspondences (approximately 2,000–4,000 landmarks per specimen) |

---

## Step 4 — Update the Surface Toolbox Module

Before batch processing, update **Surface Toolbox** to support batch execution using [code here](https://github.com/3D-fossils-Haag/nsm/blob/main/SurfaceToolbox.py).

1. Open **Surface Toolbox**
2. Click **Reload & Test → Edit**
3. Replace the contents of `SurfaceToolbox.py` with the updated version
4. Save `SurfaceToolbox.py`
5. Click **Reload & Test → Reload**

---

## Step 5 — Batch Smooth the Meshes

Run **Batch Processing** using **Surface Toolbox**.

| Parameter | Value |
|---|---|
| Input folder | `alignedModels/` |
| Output folder | `alignedModels_smoothed/` |
| Clean | ✓ |
| Smooth | ✓ |
| Method | Taubin |
| Iterations | 50 |
| Pass band | 0.1 |
| Boundary smoothing | True |
| Fill Holes | 330 |
| Extract Largest Component | ✓ |

Click **Run Batch**.

<p align="center">
<img src="https://github.com/3D-fossils-Haag/nsm/blob/main/images/b.png" width="600">
</p>

---

## Step 6 — Convert PLY Meshes to VTK

Convert the smoothed meshes using [ply_to_vtk.py](https://github.com/3D-fossils-Haag/nsm/blob/main/ply_to_vtk.py).

Run:

```bash
python ply_to_vtk.py alignedModels_smoothed vertebrae_meshes
```

This converts the smoothed meshes from `.ply` to `.vtk`.

---

## Step 7 — Remove Excluded Specimens

Using your file browser:

Move all **Brookesia** and **fossil** specimens (files beginning with `zzzz_`) into the `exclu/` directory before training.

---

## Step 8 — Train the NSM Model

Open `train_model.py` and update the run name:

```python
RUN_NAME = "run_vDD"  # Update as desired
```

Modify any desired training parameters in:

```
vertebrae_config.json
```

Save both files, then run:

```bash
python train_model.py
```

---

## 🎉 Complete!

Your dataset has now been preprocessed and is ready for NSM model training.