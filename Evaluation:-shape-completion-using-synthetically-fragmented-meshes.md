# Build Fragmented Data for Shape Completion

---

## Step 1 — Load MorphoWeave in 3D Slicer
Note: if it is your first time using MorphoWeave in 3D Slicer, please follow the tutorial [here](https://github.com/agporto/SlicerMorphoWeave/tree/main/tutorial) to familiarize yourself. 

Open **3D Slicer** and navigate to:

```
MorphoWeave → Database
```

Configure the following parameters:

| Parameter | Value |
|---|---|
| Location | Folder containing the MorphoWeave outputs |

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
MorphoWeave → Segmentation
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
MorphoWeave → Shape Completion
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

python create_partial_meshes.py \
    vertebrae_meshes \
    run_v56/shape_completion/meshes/segments \
    run_v56/shape_completion/meshes/partial_meshes
```

This converts the generated mesh segments into partial meshes for evaluation.

---

## Step 5 — Evaluate Shape Completion - use a grid search to determine parameters that produce the best reconstructed shapes

Use the generated partial meshes as input to [shape_completion_grid_search.py](https://github.com/3D-fossils-Haag/nsm/blob/main/shape_completion_grid_search.py):

```bash
python shape_completion_grid_search.py
```

This script evaluates shape completion performance using the fragmented dataset vs ground truth intact meshes. First, it does a grid search with `N_TRIALS` for `N_TRIAL_INF` specimens. After determining a config with the best reconstruction parameters (based on chamfer distance), a final round of inference on `N_FINAL_INF` specimens is done to calculate a final chamfer score.

Update file paths and parameter values where you see "TO DO" in the script.

Note: Due to the number of meshes reconstructed, this script can take several hours to days to run. It is recommended to try everything out with a small folder of ~10 meshes before using the whole dataset.

---

## Step 5b — Evaluate Shape Completion - Use the best parameter set from 5a to get stats for train/val/test splits
Use the best config generated in 5a as input to [shape_completion_eval.py](https://github.com/3D-fossils-Haag/nsm/blob/main/shape_completion_eval.py):

```bash
python shape_completion_eval.py
```

This script uses the best reconstruction parameters determined in 5a to calculate chamfer scores for train/val/test data to be used for model benchmarking.

Update file paths and parameter values where you see "TO DO" in the script.

---

## 🎉 Complete!

Your fragmented dataset has now been generated and is ready for shape completion evaluation.