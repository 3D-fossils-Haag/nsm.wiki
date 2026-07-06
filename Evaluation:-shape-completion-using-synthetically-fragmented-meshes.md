# Build Fragmented Data for Shape Completion

---

## Step 1 — Load Atlas
Note: if it is your first time using ATLAS in 3D Slicer, please follow the tutorial [here](https://github.com/agporto/ATLAS/tree/main/tutorial) to familiarize yourself. 

Open **3D Slicer** and navigate to:

```
ATLAS → Database
```

Configure the following parameters:

| Parameter | Value |
|---|---|
| Location | Folder containing the ATLAS outputs |

Click **Load Selected**.

Verify that:

- The SSM visualization loads.
- The template mesh appears in the 3D viewer.

<p align="center">
<img src="https://github.com/3D-fossils-Haag/nsm/blob/main/images/c.png" width="600">
</p>

---

## Step 2 — Configure Segmentation

Navigate to:

```
ATLAS → Segmentation
```

Configure the following parameters:

| Parameter | Value |
|---|---|
| Meshes folder | `alignedModels/` (aligned, scale-normalized meshes) |
| Markups folder | `alignedLMs/` |
| Output folder | `run_vDD/` |

> **Note:** It is recommended to test the workflow on a small dataset (3–5 meshes) before processing the full dataset.

---

## Step 3 — Generate Mesh Segments

Navigate to:

```
ATLAS → Shape Completion
```

Configure the following parameters:

| Parameter | Value |
|---|---|
| Meshes | `segments` |
| # segments (k) | `7` |
| kNN on loci | `12` |
| 1-ring smoothing iterations | `1` |
| Feature vs spatial weight alpha | `0.7` |
| K grid | `10,12,15,18` |
| Alpha grid | `0.5,0.7,0.9` |
| Write `.vtp` with `SegId_SegID-smooth` | ✓ |
| Preview first N in scene | `0` |

Click **Run**.

<p align="center">
<img src="https://github.com/3D-fossils-Haag/nsm/blob/main/images/d.png" width="600">
</p>

---

## Step 4 — Generate Partial Meshes

Open a terminal in the **NSM** Conda environment and run [create_partial_meshes.py](https://github.com/3D-fossils-Haag/nsm/blob/main/create_partial_meshes.py):

```bash
cd ~/NSM/nsm

CUDA_VISIBLE_DEVICES=1 python create_partial_meshes.py \
    vertebrae_meshes \
    run_v56/shape_completion/meshes/segments \
    run_v56/shape_completion/meshes/partial_meshes
```

This converts the generated mesh segments into partial meshes for evaluation.

---

## Step 5 — Evaluate Shape Completion

Use the generated partial meshes as input to [shape_completion_finetune.py](https://github.com/3D-fossils-Haag/nsm/blob/main/shape_completion_finetune.py):

```text
python shape_completion_finetune.py
```

This script evaluates shape completion performance using the fragmented dataset.

---

## 🎉 Complete!

Your fragmented dataset has now been generated and is ready for shape completion evaluation.