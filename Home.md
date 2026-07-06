## Welcome to the Squamate Vertebra NSM Wiki!

This wiki provides comprehensive documentation for understanding, training, and using the SDF-based neural generative shape model built using >2000 Squamate vertebrae (many lizards and some snakes).


🦎  **Quick Start**

-   Overview: High-level introduction to the project goals and
    architecture.
-   Installation: Step‑by‑step instructions for setting up the
    environment ([link](https://github.com/3D-fossils-Haag/nsm#installation)).
-   Data Preparation: How to format and preprocess input meshes and
    landmarks for training. Use ATLAS in 3D Slicer to align and scale your input data ([NSM specific tutorial](https://github.com/3D-fossils-Haag/nsm/wiki/Preprocess-data-to-train-NSM); [ATLAS tutorial](https://github.com/agporto/ATLAS/tree/main/tutorial)).
-   Training Guide: Explanation of training stages, hyperparameters, and
    troubleshooting ([link](https://github.com/3D-fossils-Haag/nsm#training)).
-   Evaluation: For classification, run [classify_vertebrae.py](https://github.com/3D-fossils-Haag/nsm/blob/main/classify_vertebrae.py) for Train/Val/Test images and inspect csv for accuracy. For shape completion, follow directions [here](https://github.com/3D-fossils-Haag/nsm/wiki/Evaluation:-shape-completion-using-synthetically-fragmented-meshes).
-   Inference: How to format and preprocess input fossils for inference ([link](https://github.com/3D-fossils-Haag/nsm/wiki/Fossil-Preprocessing)). 
-   Use cases: Shape completion (broken specimens), Classification (species and vertebral position), Landmark transfer, Latent space exploration



🦴  **Use Cases**

1. Shape Completion   
Fill in missing parts of an incomplete vertebrae - predict missing structures of a missing vertebrae by sampling points on intact surfaces. Guide to hyperparameters used for shape completion [here](https://github.com/aubricot/nsm/wiki/Fossil-shape-completion:-Optimization-guide-for-hyperparameters).

2. Classification   
Classify an unknown vertebrae - predict the species and spinal position (Example: Tupinambis teguixin C3) based on the top 5 closest matches from our training dataset

3. Landmark transfer   
Transfer landmarks from mean/median specimen to other specimens to see how model is interpreting shape and position

4. Latent Space Exploration   
PCA, t‑SNE, UMAP, Isomap, visualization examples (video and grid generation), and interpretation methods.



🔮  **Example Workflows**

-   Training from scratch
-   Fine‑tuning on a new specimen set
-   Generating meshes from random latent samples ([link](https://github.com/3D-fossils-Haag/nsm#create-meshes))
-   Projecting landmarks onto generated meshes ([link](https://github.com/3D-fossils-Haag/nsm/blob/main/interpolate_landmarks.ipynb))
-   Preprocess a fossil specimen for inference ([link](https://github.com/3D-fossils-Haag/nsm/wiki/Fossil-Preprocessing))
-   Shape completion for partial vertebra specimens (ex: fossils; [link](https://github.com/3D-fossils-Haag/nsm/blob/main/demos/shape_completion_demo.ipynb))
-   Classification (species and spinal position) for unknown vertebra specimens (ex: fossils; [link](https://github.com/3D-fossils-Haag/nsm/blob/main/demos/classification_demo.ipynb))

------------------------------------------------------------------------