# Hybrid Machine Learning & Causal Inference Framework for Personalized Medicine

## 🚀 About the Project
This repository hosts a production-grade, multi-language data science pipeline designed for cardiovascular healthcare analytics. By bridging **Python's high-performance machine learning ecosystem** with **R's rigorous biostatistical engine**, this project successfully combines predictive mortality modeling with deep clinical survival inference using heart failure clinical records.

## 🛠️ Tech Stack & Architecture
* **Language Ecosystem:** Python 3.x & R Programming (via `rpy2` runtime interoperability)
* **Predictive Modeling (Python):** 
  * Extreme Gradient Boosting (`XGBoost Classifier`)
  * Performance: **ROC-AUC Score: 0.8151** | Accuracy: **82%**
* **Statistical & Survival Analysis (R):**
  * Kaplan-Meier Survival Estimator (Stratified by Ejection Fraction thresholds)
  * Cox Proportional Hazards Regression Model (`Concordance Index: 0.729`, $p < 10^{-14}$)

## 📊 Key Results & Insights
* **Risk Stratification:** Effectively identifies high-risk patient phenotypes using critical clinical biomarkers such as *Ejection Fraction*, *Serum Creatinine*, and *Serum Sodium*.
* **Clinical Interpretability:** Moves beyond black-box predictions by quantifying precise hazard ratios and time-to-event survival probabilities.

## 📂 Project Structure
```text
├── heart_failure_clinical_records_dataset.csv  # Clinical Dataset
├── Hybrid_Framework.ipynb                      # Main Google Colab Notebook (Python + R)
└── README.md                                   # Project Documentation
👨‍💻 Author
​Final-year Statistics Student aspiring to specialize in Biostatistics and Health Data Science. Feel free to connect or reach out for collaborations
Md Shahrin parvez
