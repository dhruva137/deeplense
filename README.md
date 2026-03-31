# DeepLense GSoC 2026 Submission

This repository contains finalized solutions for the ML4SCI DeepLense GSoC 2026 application tests, covering classification, physics-guided learning, and diffusion-based generative modeling for strong gravitational lensing.

---

## Project Structure

### 1. Common Test 1: Classification  
- **Path:** `common_test1_classification/common_test1_classification.ipynb`  
- **Task:** Multi-class classification of gravitational lensing images into *No Substructure*, *Subhalo*, and *Vortex*.  
- **Approach:** ResNet-50 with Squeeze-and-Excitation (SE) attention, AMP training, and D4 symmetry-based test-time augmentation.

---

### 2. Test 7: Physics-Guided Network (PINN)
- **Path:** `test7_physics_guided/test7_physics_guided.ipynb`  
- **Task:** Physics-informed classification incorporating gravitational lensing constraints.  
- **Approach:**  
  - Radial coordinate channels \((x, y, r)\) to encode impact parameter  
  - Azimuthal variance-based physics loss enforcing symmetry constraints  
  - ResNet-50 + SE backbone  
- **Reference:** https://arxiv.org/abs/2112.12121  

---

### 3. Test 8: Diffusion Models (DDPM)
- **Path:** `test8_diffusion/test8_diffusion.ipynb`  
- **Task:** High-fidelity image generation of gravitational lensing systems.  
- **Approach:**  
  - U-Net based Denoising Diffusion Probabilistic Model (DDPM)  
  - Sinusoidal timestep embeddings  
  - Self-attention at lower resolutions  
  - Balanced encoder–decoder skip connections (corrected architecture)  

---

## Environment Setup

Ensure Python 3.8+ is installed.

### 1. Clone Repository
```bash
git clone https://github.com/dhruva137/deeplense.git
cd deeplense
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run Notebooks
```bash
jupyter notebook
```

---

## Notes

- Physics priors are explicitly embedded via coordinate augmentation and symmetry-based loss design.  
- Diffusion model architecture is optimized for stability and efficiency on Kaggle T4 GPUs.  
- All experiments follow reproducible pipelines and align with DeepLense evaluation criteria.

---

## Acknowledgment

Completed as part of the application for **ML4SCI DeepLense — GSoC 2026**.
