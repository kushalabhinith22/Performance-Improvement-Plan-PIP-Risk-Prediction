# 🏢 Workplace Performance Improvement Plan (PIP) Risk Prediction

## 📌 Project Overview
This project uses Machine Learning to predict whether an employee may require a Performance Improvement Plan (PIP) based on workplace performance, attendance, productivity, and work quality indicators.

The objective is to help HR teams identify employees who may benefit from timely training, guidance, and performance improvement support.

## 🎯 Project Objectives
- Predict employee PIP requirements using Machine Learning.
- Identify key factors associated with employee performance.
- Analyze attendance, productivity, KPI scores, and work quality.
- Compare multiple classification algorithms.
- Improve model performance through hyperparameter tuning.
- Perform model interpretation and fairness analysis.

## 📊 Dataset Information
- Total Records: 6,240
- Total Features: 26 (including target variable)
- Target Variable: `pip_required`
- Problem Type: Binary Classification

**Target Classes:**
- 0 – PIP Not Required
- 1 – PIP Required

## 🛠️ Tools & Technologies
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## 🔍 Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Missing Value Treatment
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Train-Test Split
6. Numerical Scaling and Categorical Encoding
7. Classification Model Development
8. Hyperparameter Tuning using GridSearchCV
9. Model Evaluation and Comparison
10. Feature Importance and Interpretation
11. Fairness Analysis
12. HR Recommendations

## 🤖 Machine Learning Models
- Logistic Regression
- Tuned Logistic Regression
- Decision Tree Classifier
- Bagging Classifier
- AdaBoost Classifier
- Random Forest Classifier (Feature Importance)

## 📈 Model Performance

The Tuned Logistic Regression model was selected as the preferred candidate.

| Metric | Baseline | Tuned |
|---|---:|---:|
| Accuracy | 86.1% | 80.7% |
| Precision | 73.3% | 51.3% |
| Recall | 48.2% | 79.3% |
| F1 Score | 58.2% | 62.3% |
| ROC-AUC | 88.2% | 88.1% |

## 🔑 Key Findings
- Employees requiring PIP had lower average KPI scores and quality scores.
- Lower goal completion and attendance were associated with PIP requirements.
- Higher overdue tasks, rework counts, and client escalations were observed among employees requiring PIP.
- KPI Score and Quality Score were the two most important features in Random Forest feature importance analysis.

## ⚖️ Fairness & Responsible Use
- Evaluated model performance across gender and departments.
- Examined differences in precision and recall between employee groups.
- Model predictions are intended only as early-warning indicators.
- Final employee-related decisions must involve fair human review.

## 🏁 Conclusion
The tuned Logistic Regression model achieved a recall of 79.3% and an F1-score of 62.3%.

The project demonstrates how Machine Learning can support HR analytics by identifying potential performance support needs and providing data-driven insights.

The model should not be used as the sole basis for employee PIP decisions.

## 🚀 Future Scope
- Explore advanced classification algorithms.
- Perform threshold optimization.
- Implement SHAP-based model explainability.
- Improve fairness evaluation.
- Develop an HR analytics dashboard.

## 📂 Project Files
- `PIP_Risk_Prediction.ipynb` – Complete notebook containing data preprocessing, EDA, feature engineering, model training, evaluation, and fairness analysis.

---
**Developed by Kushal Abhinith**
