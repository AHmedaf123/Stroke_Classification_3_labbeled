# Brain Stroke CT Classification with XAI

## Overview
Classify brain CT scans into three classes — Normal, Bleeding, Ischemia — using deep learning (PyTorch) with LIME-based explanations. This repo contains trained models, notebooks for training and inference, and sample images.

## Contents
- **Notebooks**
  - `brain-classification-3-labbeled-ct.ipynb` — training pipeline (requires dataset)
  - `prediction-with-lime.ipynb` — inference + LIME explanations
  - `notebookc3e62f469e (1).ipynb` — additional analysis
- **Models**
  - `best_brain_ct_model_full.pt` (~92MB)
  - `best_model.pt` (~276MB)
- **Samples**
  - `images.jpg`, `images_large_22_27816_04b.jpeg`

## Requirements
- Python 3.10–3.11
- See `requirements.txt`

## Quickstart
1. Create and activate a virtual environment
   - Windows (PowerShell):
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate
     ```
   - macOS/Linux:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

## Usage
- Open the notebooks with Jupyter:
  ```bash
  jupyter notebook
  ```
- Training: use `brain-classification-3-labbeled-ct.ipynb` (configure dataset paths as needed).
- Inference + XAI: use `prediction-with-lime.ipynb` and set the model path to one of the provided `.pt` files.

## Notes
- For GPU acceleration, install the CUDA-specific wheels for `torch`/`torchvision` matching your CUDA version (see PyTorch install guide).
- Dataset is not included; configure paths in the training notebook. Sample images are provided for quick sanity checks.