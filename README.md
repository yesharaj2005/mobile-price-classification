# Mobile Price Classification

End-to-end machine learning workflow in Python for classifying mobile phones into price categories, including model tuning and model persistence using `joblib`.

## Overview
- **Goal:** Predict mobile price tiers from device specifications using a supervised classification workflow.
- **Notebook:** `mobile-price-classification.ipynb`
- **Saved Model:** `mobile-price-cls-model.joblib`

## Workflow & Key Steps
1. **Data & Preprocessing:** Loaded and prepared the dataset (`Data/`), inspecting features and target classes.
2. **Model Training & Tuning:** Trained and tuned a K-Nearest Neighbors (KNN) classifier (`y_gs_knn_preds`) to predict price categories.
3. **Persistence & Verification:** Saved the trained model to `mobile-price-cls-model.joblib` and verified that reloading the saved model reproduces predictions (`y_loaded_preds`) consistently.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yesharaj2005/mobile-price-classification.git
   cd mobile-price-classification
   ```
2. Install dependencies (`numpy`, `pandas`, `scikit-learn`, `joblib`, `jupyter`) and open `mobile-price-classification.ipynb` in VS Code or Jupyter.
