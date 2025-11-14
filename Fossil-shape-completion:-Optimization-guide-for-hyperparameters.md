# Two-Phase Latent Optimization: Hyperparameter Guide for Shape Completion for fossil (or extant) vertebra
Parameters to fine-tune to get nicer shape completion for fossil vertebrae using shape_completion.py.

---

### **Phase 1 — Coarse Latent Search**
**Goal:** Capture global proportions and identity from the partial specimen.

**Characteristics:**
- Higher learning rate
- Weak regularization
- Loose or no latent clamping
- Allows large latent movement
- Includes some non-zero SDF samples

**Outcome:**
- Good global shape
- Poor fine details
- May still have holes or rough regions


### **Phase 2 — Fine Surface Refinement**
**Goal:** Make the predicted surface tightly match the partial geometry.

**Characteristics:**
- Low learning rate
- Stronger regularization
- Tighter latent clamping
- Heavier emphasis on SDF = 0 surface points
- Uses ±eps near-surface samples

**Outcome:**
- Smooth surfaces
- Accurate local details
- Cannot correct large global errors

---

### **Hyperparameters**

**Learning Rate (lr)**   
Phase 1:
- Encourages broad/global movement in latent space
- Typical: `1e-3 – 5e-3`

Phase 2:
- Needed for stable fine-scale refinement
- Typical: `1e-4 – 5e-5`


---
**Regularization (lambda_reg)**   
Phase 1:
- Weak regularization allows global deviation
- Typical: `1e-6 – 1e-5`

Phase 2:
- Stronger regularization stabilizes refinement
- Typical: `1e-4 – 5e-4`


---
**Latent Clamp (clamp_val)**   
Phase 1:
- Often None or very loose

Phase 2:
- Tighter clamp prevents unstable or unrealistic latent excursions
- Typical: `2–3 × latent_std` or fixed like `2.0`

---
**Partial points sampling with sample_near_surface()**   
Close epsilon (eps):  
samples points ± eps distance from surface to generate some non-zero SDF's for smoother convergence, but are close to surface (refine local optimum)   
Typical:  `0.003 - 0.01`

Fraction non-zero samples (fraction_nonzero):  
what percentage of points to sample that have non-zero SDF's, but are close to the surface   
Typical:  `0.2 - 0.3`
 
Far episilon (far_eps):  
samples points ± eps distance from surface to generate some non-zero SDF's for more stable convergence, but are far from surface (regularization; refine global optimum)   
Typical:  `0.02 - 0.07`

Fraction far samples (fraction_far):  
what percentage of points to sample that have non-zero SDF's but are far from the surface 
Typical: `0.05 - 0.01`

---
**Iterations**   
Phase 1: `1000–3000`   
Phase 2: `3000–10000`

---

# Summary Table

| Desired Outcome        | What to Adjust                               | Phase   |
|------------------------|-----------------------------------------------|---------|
| More deviation from mean  | Increase LR, decrease reg, loosen clamp       | Phase 1 |
| More local detail      | Decrease LR, increase reg, tighten clamp      | Phase 2 |
| Fewer holes            | Increase non-zero SDF %, increase eps         | Phase 1 |
| Smoother surface       | Decrease LR, increase reg, more SDF=0 samples | Phase 2 |
| Remove floating blobs  | Add far samples, increase reg                 | Phase 2 |
| Closer to partial      | Decrease reg                                  | Phase 2 |
| More stability         | Tighten clamp                                 | Phase 2 |
