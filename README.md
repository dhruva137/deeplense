# DeepLense GSoC 2026 Submission

This repository contains the finalized solutions for the ML4SCI DeepLense Google Summer of Code (GSoC) 2026 application tests.

## Project Structure

The repository is organized into three primary tasks:

### 1. Common Test 1: Classification
*   **Path:** `common_test1_classification/common_test1_classification.ipynb`
*   **Task:** Multi-class classification of gravitational lensing images into No Substructure, Subhalo, and Vortex classes using EfficientNet-B0.

### 2. Test 7: Physics-Guided Network
*   **Path:** `test7_physics_guided/test7_physics_guided.ipynb`
*   **Task:** Regression for lensing parameters using a Physics-Guided Neural Network (PGNN) to ensure physical consistency.

### 3. Test 8: Diffusion Models
*   **Path:** `test8_diffusion/test8_diffusion.ipynb`
*   **Task:** High-fidelity image generation and parameter sampling using Denoising Diffusion Probabilistic Models (DDPM).

## Environment Setup

Ensure you have Python 3.8+ installed.

1.  **Clone the Repository:**
    ```bash
    git clone <repository-url>
    cd deeplense-gsoc2026
    ```

2.  **Install Requirements:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Execute Notebooks:**
    Navigate to the desired task directory and launch `jupyter notebook`.

---
*Completed as part of the application for the **ML4SCI DeepLense** organization, GSoC 2026.*

