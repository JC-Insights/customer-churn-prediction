# 📊 Customer Churn Prediction | Business Analytics

**Academic portfolio project · Classification · Customer Segmentation · Business Insights**

> ⚡ **Executive summary:** Analyzed **4,000 gym membership records** to explore churn patterns, compare two predictive models, and investigate customer segments. In a reproducible **stratified 80/20 hold-out test**, Logistic Regression achieved **93.50% accuracy**, compared with **92.25%** for Random Forest. These are test-set metrics, **not evidence of realized retention improvement**.

---

## 🎯 Business Problem

Customer attrition affects membership-based businesses. This academic project explores which recorded characteristics are **associated** with churn and whether a classification model could support further investigation of potential retention opportunities.

**Goal:** Build and compare predictive models, describe customer segments, and propose testable operational hypotheses without presenting correlations as causes.

## ⚡ Key Results

| Measure | Revised result |
|:--|--:|
| Membership records | **4,000** |
| Recorded churn cases | **1,061 (26.53%)** |
| Missing values / duplicate rows | **0 / 0** |
| Logistic Regression test accuracy | **93.50%** |
| Random Forest test accuracy | **92.25%** |

### 🧪 Model comparison

**Evaluation:** stratified train/test split (80/20, `random_state=0`); churn is the positive class. Logistic Regression uses a StandardScaler pipeline and `max_iter=1000`. Random Forest uses 100 trees and `random_state=0`.

| Metric | Logistic Regression | Random Forest |
|:--|--:|--:|
| Accuracy | **93.50%** | 92.25% |
| Precision (churn) | **89.60%** | 87.50% |
| Recall (churn) | **85.38%** | 82.55% |
| ROC-AUC | **97.80%** | 97.02% |

**💡 Interpretation:** Logistic Regression performs better on this single held-out test under the documented settings. It should not be described as universally superior. The preferred metric and decision threshold depend on the cost of missing churn cases versus contacting customers who would stay. These results are not a deployment forecast.

## 🧠 Analytical Approach

1. **Data quality:** reviewed columns, missing values, duplicates, and churn distribution.
2. **Exploratory analysis:** compared observed characteristics of retained and churned customers and measured correlations.
3. **Predictive modeling:** compared Logistic Regression (training-only scaling) with Random Forest on the same stratified test split.
4. **Model evaluation:** examined accuracy, precision, recall, ROC-AUC and confusion matrices.
5. **Customer segmentation:** standardized predictor variables, excluded the churn target from clustering, and explored K-Means with five clusters.
6. **Business interpretation:** distinguished associations and predictive performance from causal effects or implemented retention improvements.

## 📈 Descriptive Insights

| Feature | Retained customers (mean) | Churned customers (mean) |
|:--|--:|--:|
| Membership lifetime | 4.71 | 0.99 |
| Contract period | 5.75 | 1.73 |
| Current-month class frequency | 2.03 | 1.04 |
| Additional charges | 158.45 | 115.08 |

These values describe the dataset; they do **not** establish why members left. `Lifetime` and current-month activity may also require careful review for timing and information leakage before real-world prediction.

## 🧩 Exploratory Segmentation

K-Means was fitted to **standardized predictor features**, with the churn target excluded. Five clusters were retained to compare with the original academic exercise, not because five was established as optimal.

| Cluster label* | Records | Observed churn rate |
|:--|--:|--:|
| 0 | 544 | 45.04% |
| 1 | 936 | 2.24% |
| 2 | 646 | 24.61% |
| 3 | 1,107 | 52.66% |
| 4 | 767 | 6.91% |

*Cluster numbers are arbitrary labels. These are **observed group rates**, not causal estimates or validated intervention targets. Different scaling, features, seeds, or cluster counts may change the segmentation. Sampled silhouette scores were approximately 0.123 (k=3), 0.131 (k=4), 0.124 (k=5), and 0.123 (k=6), indicating that the five-group solution is exploratory rather than uniquely supported.*

## 💡 Business Implications & Proposed Follow-ups

- Investigate early engagement and onboarding patterns for groups with higher observed churn.
- Validate when each feature becomes available relative to the intended prediction date.
- Compare models using the business cost of false positives and false negatives, not accuracy alone.
- If a retention intervention is proposed, test it prospectively with a suitable control group and measure retention uplift before claiming impact.

**No intervention, reduced churn, revenue recovery, or ROI was demonstrated in this academic project.**

## ⚠️ Limitations

- One historical dataset and a single hold-out test do not establish production generalization.
- Correlations and model feature importance are not causal evidence.
- `Avg_class_frequency_current_month`, `Lifetime`, and contract-related fields require **temporal availability / leakage checks**.
- Model deployment would require temporal validation, calibration, privacy review, drift monitoring, and decision-threshold selection.
- The clustering solution depends on feature selection, standardization and the choice of k.

> **Methodology note:** Findings are conditional on the supplied dataset and documented modeling assumptions. This revised analysis supersedes earlier README claims that Random Forest was the winner in every metric or that retention improvements were implemented.

## 🛠️ Tools

`Python` · `pandas` · `NumPy` · `scikit-learn` · `Logistic Regression` · `Random Forest` · `K-Means` · `Exploratory Data Analysis` · `Model Evaluation`

## 📁 Reproducibility

- **Revised notebook:** [`customer_churn_analysis_revised.ipynb`](customer_churn_analysis_revised.ipynb)
- **Original academic notebook:** [`customer-churn-prediction.ipynb`](customer-churn-prediction.ipynb), preserved as a record of the initial work.
- **Dataset:** [`gym_churn_us.csv`](gym_churn_us.csv). Confirm publication permission before sharing data publicly.

To reproduce, place `gym_churn_us.csv` alongside the revised notebook and run it with pandas, NumPy, matplotlib, scikit-learn and Jupyter. Results may vary with library versions; the notebook documents the random seeds and model settings.

---

### 👤 Author

**Juan Carlos Vértiz Millán**  

*Business Operations & Analytics | Process Improvement | Data Analysis & Reporting*

*Part of JC Insights | Personal Analytics Portfolio*
