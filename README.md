# Employee Attrition Prediction & Retention Insights

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/ML-LightGBM%20%2F%20XGBoost-green)
![Analysis](https://img.shields.io/badge/Focus-People%20Analytics-orange)

## 📌 Overview
This project develops a machine learning pipeline to predict employee attrition using structured HR data. Beyond simple classification, the project focuses on translating model outputs into actionable workforce planning insights, demonstrating how data science can reduce the high costs associated with employee turnover in Human Capital Management (HCM) contexts.

## 📊 Dataset
* **Source:** [IBM HR Analytics Employee Attrition Dataset (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
* **Description:** Employee-level data including demographics, role information, compensation, performance indicators, and tenure.
* **Target Variable:** Binary attrition label (Yes/No).

## 🚀 The Approach

### 1. Exploratory Data Analysis (EDA)
* Analyzed attrition patterns across job satisfaction, overtime, and compensation.
* Addressed class imbalance and identified behavioral markers linked to churn.

### 2. Feature Engineering & Modeling
* **Engineering:** Encoded categorical variables and engineered new features related to tenure and compensation ratios.
* **Baseline:** Logistic Regression.
* **Challenger Models:** Gradient Boosted Trees (**LightGBM / XGBoost**) to capture complex interactions in HR data.

### 3. Evaluation & Interpretability
* **Metrics:** Evaluated performance using **AUC-ROC**, Precision, and Recall.
* **Lift Analysis:** Used lift-by-decile analysis to isolate high-risk employee segments for targeted HR intervention.
* **XAI:** Applied **SHAP values** to demystify "black-box" predictions and identify global drivers like overtime and job role.



### 4. Actionable Strategy
* **Risk Tiering:** Segmented employees into Low, Medium, and High attrition risk tiers.
* **Intervention Mapping:** Proposed specific retention actions—such as workload reviews for employees driven by overtime or compensation adjustments for high-performers in the high-risk tier.

## 📈 Key Results
* **Performance:** Gradient boosted models significantly improved the ability to rank-order risk compared to baseline methods.
* **Efficiency:** Lift analysis confirmed that the majority of attrition events were concentrated in the top-predicted deciles.
* **Clarity:** SHAP analysis provided stakeholder-friendly explanations, making the model’s reasoning transparent for HR leadership.

## 🛠 Tools & Technologies
* **Data:** Python, Pandas, NumPy
* **ML Frameworks:** Scikit-learn, LightGBM, XGBoost
* **Explainability:** SHAP
* **Visualization:** Matplotlib, Seaborn

## 💼 Resume Highlights
* **People Analytics:** Developed an end-to-end attrition prediction model using Gradient Boosting, achieving high ranking performance for identifying at-risk employees.
* **Strategic Insights:** Leveraged SHAP interpretability and lift-by-decile analysis to transform raw predictions into a tiered retention strategy for HR stakeholders.