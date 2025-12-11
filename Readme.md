# Particle Classification using Machine Learning (Photon vs Pion)

This project performs end-to-end particle classification using calorimeter voxel data. It includes data loading, preprocessing, feature engineering, model training, evaluation, and SHAP-based explainability.

---

## 🚀 Project Overview

- Load 5 photon and 5 pion CSV files  
- Label data (photon = 0, pion = 1)  
- Merge datasets and fill missing values  
- Create physics-inspired features (E_total, E_max, E_mean, E_std, n_hits)  
- Train XGBoost, Random Forest, and MLP Neural Network  
- Evaluate with Accuracy, Confusion Matrix, ROC Curve, AUC  
- Explain predictions using SHAP values  

---

## 📁 Features Implemented

- Data loading from Google Drive  
- Cleaning & preprocessing  
- Feature engineering  
- Model training (XGBoost, Random Forest, MLP Neural Network)  
- Performance visualization (CM, ROC, AUC)  
- SHAP explainability plots  

---

## 🧩 Workflow Summary

### **1. Data Loading & Preprocessing**
- Load 5 photon and 5 pion CSV files  
- Combine them into one dataset  
- Replace NaN values with zero  
- Assign labels: photon = 0, pion = 1  

### **2. Feature Engineering**
Created physics-inspired features:

- `E_total`  
- `E_max`  
- `E_mean`  
- `E_std`  
- `n_hits`

Includes visualization of total energy distributions for both particle types.

### **3. Model Training**
Models trained on a 75/25 split:

- XGBoost Classifier  
- Random Forest Classifier  
- MLP Neural Network  

### **4. Model Evaluation**
Generated:

- Accuracy scores  
- Confusion matrices  
- ROC curves  
- AUC values  

### **5. Explainable AI (SHAP)**
- SHAP TreeExplainer applied to XGBoost  
- Bar summary and detailed SHAP plots generated  

---

## 📦 Installation

Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap
```
## 📦 Colab SHAP Fix

To install SHAP properly in Google Colab, run:

```bash
pip install shap --no-binary shap
```

## 📊 Outputs Generated

The notebook produces the following outputs:

- Model accuracy comparison table  
- Confusion matrix heatmaps  
- ROC curve comparison  
- SHAP feature-importance plots  

---

## 📝 Notes

- Photon and pion showers have different calorimeter signatures.  
- Features such as `E_total`, `E_max`, and `n_hits` are powerful discriminators.  
- The project is fully runnable inside **Google Colab**.  

---

## ▶️ How to Run (Colab)

1. Upload dataset folders to **Google Drive**  
2. Mount the drive in Colab  
3. Execute all notebook cells sequentially  

---
