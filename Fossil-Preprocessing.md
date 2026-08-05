# Fossil Data Preprocessing for NSM Inference

---

## Step 1 — Open 3D Slicer

Open the 3D Slicer application on your computer.

---

## Step 2 — Load Fossil Mesh

Use the **Data Module** to load your fossil mesh into 3D Slicer.
<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/1.png" width = 600>
</p>

---

## Step 3 — Surface Toolbox: Smooth and Clean the Mesh

Go to the **Surface Toolbox** and configure the following parameters, then click **Apply**:

| Parameter | Value |
|---|---|
| Input model | `path/to/your/fossil/mesh` |
| Output model | `path/to/your/fossil/mesh_smooth` |
| Clean | ✓ |
| **Uniform Remesh** | |
| → Number of points | 10.0k |
| → Subdivide | 0 |
| **Smooth** | |
| → Method | Taubin |
| → Iterations | 50 |
| → Pass band | 0.12 |
| → Boundary smoothing | True |
| **Fill holes** | |
| → Maximum hole size | 300.0 |
| Extract Largest Component | ✓ |

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/2.png" width = 600>
</p>

---

## Step 4 — Convert to Segmentation Node

Return to the **Data Module**:

1. **Right-click** the smoothed output mesh
   - Select **"Convert model to segmentation node"**

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/3.png" width = 600>
</p>

2. **Right-click** on the segment
   - Select **"Export visible segments to binary labelmap"**

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/4.png" width = 600>
</p>

3. Toggle visibility so only the segmentation and label map nodes are visible
   - Click the 👁️ eyeball icon on your smoothed mesh to turn off its visibility

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/5.png" width = 600>
</p>

---

## Step 5 — Segment Editor Module

Go to the **Segment Editor** module:

1. Select your input files created in Step 4:
   - **Segmentation:** `your_model_smooth-segmentation`
   - **Source volume:** `your_model_smooth-label`
2. Adjust the 3D Slicer view to **"Conventional"** so you can see your mesh and 3 slices through the binary labelmap volume (XY, XZ, ZY)

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/6.png" width = 600>
</p>

### Step 5c — Check and Fill Holes

> ⚠️ **Note:** Steps 5c.i–5c.vii will vary depending on the specific characteristics of your fossil mesh.

**i.** Scroll through the slice views and rotate the model view:
   - Ensure that you have **no holes**
   - If you find holes, proceed to the **Smoothing tool**

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/7.png" width = 600>
</p>

**ii–iii.** In the **Smoothing tool**, use the settings below and click **Apply**. Adjust until all holes are filled:

| Parameter | Value |
|---|---|
| Smoothing method | Closing (fill holes) |
| Kernel size | 0.800mm (23×23×23 pixels) |

> 💡 The value for kernel size depends on the resolution of your mesh. Look at the pixel value and choose based on the hole size you observe. **10–20 pixels** is a good starting point before increasing.

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/8.png" width = 600>
</p>

### Step 5d — Hollow the Mesh

After all holes are filled, make the mesh hollow. Go to the **Hollow tool** and apply the following settings:

| Parameter | Value |
|---|---|
| Use current segment as | medial surface |
| Shell thickness | 0.130mm (3×3×3 pixels) |

> 💡 The value for shell thickness depends on the resolution of your mesh. Choose a thickness to reach a value of **3×3×3 pixels**.

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/9.png" width = 600>
</p>

### Step 5e — Change Segment Color

Change the color of your segment to simplify visualizing it vs. the binary label map after hollowing.

### Step 5f — Remove Broken/Missing Pieces

Cut away broken/missing regions that you want NSM to perform shape completion for.

> 💡 This process takes some trial and error. Keep as much of your intact shape as possible to provide the model all available information, but delete broken regions so they are not counted as complete.

Use a combination of the **Scissors** and **Eraser** tools:

**Scissors:**

| Parameter | Value |
|---|---|
| Operation | Erase inside |
| Shape | Free-form |
| Slice cut | Unlimited |
| Editable Area | Everywhere |
| Editable intensity range | False |
| Modify other segments | Overwrite all |

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/10.png" width = 600>
</p>

**Eraser Tool:**

| Parameter | Value |
|---|---|
| Diameter | 3% *(adjust based on area size)* |
| Sphere Brush | False |
| Edit in 3D views | True |
| Erase all segments | False |
| Editable Area | Everywhere |
| Editable intensity range | False |
| Modify other segments | Overwrite all |

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/11.png" width = 600>
</p>

### Step 5g — Islands Tool

After you are satisfied with your hollow mesh containing only intact regions, go to the **Islands tool** and apply the following settings:

| Parameter | Value |
|---|---|
| Islands | Keep largest island |
| Minimum size | 1000 voxels |
| Editable Area | Everywhere |
| Editable intensity range | False |
| Modify other segments | Overwrite all |

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/12.png" width = 600>
</p>

---

## Step 6 — Export the Final Mesh

Return to the **Data Module**:

1. **Rename** the segment you just edited → `your_model_smooth_hollow`

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/13.png" width = 600>
</p>

2. **Right-click** on the segment → **Export visible segments to models**

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/14.png" width = 600>
</p>

3. **Right-click** on the created model → **Export to file**
   - Specify your desired directory

<p align="center">
<img src="https://raw.githubusercontent.com/3D-fossils-Haag/nsm/main/images/15.png" width = 600>
</p>

## Step 7 — Align the mesh to your train dataset atlas

Open VS Code or your preferred editor:
1. Open [align_model_to_ssm.py](https://github.com/3D-fossils-Haag/nsm/blob/main/align_model_to_ssm.py).
2. Adjust input and output directories to align and scale the fossil to the same atlas used for preparing the training data (lines 84-105). 
3. Run the script. 
```
python align_model_to_ssm.py
```

---

## 🎉 Complete!

Your fossil is now ready for inference using NSM. Proceed to the **Fossil NSM Module for Shape Completion**. 