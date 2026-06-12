# Forecasting Typing Performance (Round 3)

## 📌 Project Overview
This repository contains an automated multivariate time-series forecasting pipeline developed to predict user typing performance metrics for **Day 999** based on a historical 998-day training dataset. 

The challenge involves predicting four non-linearly correlated continuous metrics while navigating strict asymmetrical cubic and exponential error penalties:
* **WPM** (Words Per Minute) — *Cubic Penalty*
* **Raw WPM** — *Exponential Penalty*
* **Accuracy (%)** — *3x Absolute Penalty*
* **Consistency (%)** — *4x Absolute Penalty*

Developed as part of the **AI Club Tasks 2026** at the **National Institute of Technology Calicut**.

---

## 📁 Repository Structure
* `src/`: Contains the Jupyter Notebook (`model.ipynb`) implementing data loading, feature engineering, and model training routines.
* `data/`: Contains the finalized predictions output (`output.csv`) for Day 999.
* `docs/`: Contains the technical report (`report.pdf`) outlining evaluation metrics, constraints, and trade-offs.

---

## 🛠️ Data Pipeline & Methodology
1.  **Chronological Windowing:** Transformed raw sequential text logs into a supervised learning setup by implementing a rolling 7-day chronological sliding window (Days 992–998).
2.  **Feature Flattening:** Flattened the $7 \times 4$ local history matrix into a 28-dimensional context vector for the regressor.
3.  **Model Architecture:** Utilized a **Multi-Output Random Forest Regressor** to simultaneously predict all four continuous outputs, preserving the intrinsic correlations between typing speed and mechanical quality.
4.  **Optimization:** Tuned the prediction thresholds to minimize risk against extreme cubic and exponential penalty functions.

---

## 📈 Final Forecast Results (Day 999)
The model generated the following target coordinates optimized against the custom competition metrics:
* **Predicted WPM:** 96.77246
* **Accuracy:** 94.16917%
* **Raw WPM:** 102.3386
* **Consistency:** 70.22423