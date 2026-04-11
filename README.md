# 🌟 Stellar Classification Using Machine Learning (SDSS DR17)

**Course:** AASD 4001 – Mathematical Concepts for Machine Learning  
**Group 4:** Aswin Anil Bindu, Danylo Gula, Daria Ignateva, Elizaveta Khoroshilova, Jessica Bowmaster, Karthik Kunnamkumarath  
**Date:** September 29, 2025  

---

## 📌 Project Overview

This project focuses on building and evaluating multiple machine learning models to classify celestial objects into three categories:

- ⭐ Stars  
- 🌌 Galaxies  
- ☄️ Quasars (QSO)

Using data from the **Sloan Digital Sky Survey (SDSS DR17)**, we compare different classification algorithms to determine the most effective approach for stellar object classification.

---

## 🎯 Objectives

- Classify celestial objects using observational data
- Compare multiple ML models:
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - SGD Classifier
  - Support Vector Machine (SVM)
- Improve performance using feature selection and hyperparameter tuning
- Evaluate models using accuracy, precision, recall, and F1-score

---

## 📊 Dataset

- **Source:** Sloan Digital Sky Survey (SDSS DR17)
- **Size:** 100,000 observations (after cleaning: 90,632)
- **Classes:** STAR, GALAXY, QSO

### Features include:
- Photometric filters (u, g, r, i, z)
- Redshift
- Celestial coordinates (alpha, delta)
- Observational metadata (removed in feature selection stage)

---

## 🧹 Data Preprocessing

### Data Cleaning
- No missing or duplicate values
- Verified class labels integrity

### Outlier Handling
- Applied IQR method on selected numerical features
- Removed ~9.37% of extreme outliers

### Feature Selection
Removed non-informative identifiers:
- obj_id, run_id, rerun_id, cam_col, field_id  
- spec_obj_id, plate, MJD, fiber_id  

These were excluded to improve generalization and reduce noise.

---

## 🤖 Machine Learning Models

### 1. Logistic Regression
- Multinomial classification
- ~95.7% accuracy
- Strong baseline model

### 2. Decision Tree
- Max depth tuning (depth = 10)
- ~97.1% accuracy
- Highly interpretable

### 3. Random Forest ⭐ (Best Overall)
- Ensemble of decision trees
- ~97.6% accuracy
- Best balance of precision and recall

### 4. SGD Classifier
- Scalable linear model
- ~91.2% accuracy
- Fast but least accurate

### 5. Support Vector Machine (SVM)
- RBF kernel
- Best QSO recall (~0.91)
- Strong performance on non-linear boundaries

---

## 📈 Key Results

| Model              | Accuracy | QSO Recall | Notes |
|------------------|----------|------------|------|
| Random Forest     | 97.6%    | 0.85       | Best overall model |
| Decision Tree     | 96.3%    | 0.89       | Strong interpretability |
| SVM               | 95.5%    | 0.91       | Best at detecting QSOs |
| Logistic Regression | 95.5%  | 0.77       | Baseline linear model |
| SGD Classifier    | 91.2%    | 0.86       | Fast but weakest |

---

## 🧠 Key Insights

- Ensemble models outperform linear models on complex datasets
- Random Forest provides the best balance between accuracy and stability
- SVM is most effective for detecting rare class (QSO)
- Feature selection improves model robustness and reduces noise
- Identifier-based features do not contribute to prediction quality

---

## ⚙️ Techniques Used

- Data preprocessing & scaling
- Outlier detection (IQR method)
- Feature selection
- GridSearchCV hyperparameter tuning
- Cross-validation
- Confusion matrix analysis
- Classification metrics (Accuracy, Precision, Recall, F1-score)

---

## 📉 Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Special focus was placed on performance for the **QSO (minority class)**.

---

## 🚀 Conclusion

This project demonstrates that:

- Non-linear ensemble models (especially Random Forest) perform best for stellar classification
- SVM provides strong performance when recall is prioritized
- Simpler models remain valuable as baselines for comparison
- Feature engineering and preprocessing significantly impact final performance

---

## 📚 Dataset Reference

- Sloan Digital Sky Survey (SDSS DR17)
- Kaggle Dataset Source

---

## 🏁 Final Takeaway

There is no single best model — instead, each algorithm serves a different purpose depending on whether the goal is **accuracy, interpretability, or rare-class detection**.
