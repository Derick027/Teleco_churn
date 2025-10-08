# 📉 Telco Customer Churn Prediction

This project uses logistic regression to predict customer churn based on telecom usage data and customer attributes. The goal is to identify which customers are likely to cancel their subscription, enabling proactive retention strategies.

## 🎯 Project Objectives

1. 📈 **Predict customer churn** using historical telecom data by building a supervised machine learning model that classifies customers as likely to churn or not.

2. 💡 **Identify key drivers of churn** through feature selection and model interpretability, helping the business understand which factors most influence customer retention.

3. 🧹 **Preprocess and engineer features** including cleaning data, encoding categorical variables, standardizing numerical values, and selecting relevant attributes for modeling.

4. 📊 **Evaluate model performance** using key classification metrics such as Accuracy, Precision, Recall, F1-score, ROC-AUC, and Confusion Matrix to ensure reliable and explainable predictions.

---

## 📁 Project Structure

1. **Data Cleaning**
   - Missing values dropped
   - Unnecessary features removed
   - Column names standardized (`snake_case`)

2. **Feature Engineering**
   - Selected relevant numerical and categorical features
   - Encoded categorical variables (e.g., `internet_service`)
   - Standardized features for model input

3. **Modeling**
   - Trained a logistic regression model using scikit-learn
   - Used train/test split (80/20)
   - Regularization applied with `liblinear` solver

4. **Evaluation**
   - Accuracy, Precision, Recall, F1 Score, and Jaccard Index
   - Confusion Matrix visualization
   - ROC Curve and AUC Score
   - Classification Report for detailed performance
   - Feature importance visualized using coefficient values

---

## 📊 Results

| Metric          | Value      |
|------------------|------------|
| Accuracy         | 93%        |
| Precision (Churn)| 94%        |
| Recall (Churn)   | 86%        |
| F1 Score (Churn) | 90%        |
| ROC AUC Score    | ~0.95      |

> 🔍 The model performs well, especially in correctly identifying non-churners. It has slightly lower recall on churn cases, which can be tuned based on business priorities.

---

## 📈 Feature Importance

The most influential features for predicting churn (by logistic regression coefficients):

1. `customer_satisfaction`
2. `internet_service`
3. `monthly_charge`
4. `total_regular_charges`
5. `long_distance_charges`

---

## 🧪 Dependencies

- Python 3.x
- pandas
- numpy
- matplotlib
- scikit-learn

---

## 🧠 Model Evaluation and Insights

This section presents the evaluation results for the churn prediction model, including performance metrics, classification report, ROC-AUC curve, and confusion matrix. These visualizations provide a comprehensive overview of how well the model differentiates between **churn** and **no churn** customers.

---

### 📊 1. Classification Report Heatmap


The classification report heatmap summarizes the model’s **precision**, **recall**, and **F1-score** for both classes:

| Metric | No Churn | Chichurn | 
|--------|-----------|-------|
| **Precision** | 0.92 | 0.94 |
| **Recall** | 0.96 | 0.86 |
| **F1-score** | 0.94 | 0.90 |

**Interpretation:**
- The model performs **very well overall**, with an average F1-score around **0.93**.  
- **High recall (0.96)** for **No Churn** indicates the model correctly identifies most non-churning customers.  
- **Slightly lower recall (0.86)** for **Churn** shows that while the model is strong, a few churners are being misclassified as non-churners.  
- The **balanced precision and recall** across both classes suggest the model maintains a healthy trade-off between false positives and false negatives.

---

### 📈 2. ROC Curve and AUC Score


The **Receiver Operating Characteristic (ROC)** curve measures the model’s ability to distinguish between classes.

- **AUC = 0.971**

**Interpretation:**
- An **AUC score of 0.971** demonstrates **excellent discrimination** — the model can effectively separate churners from non-churners.  
- The curve rises sharply toward the top-left corner, which confirms **high true positive rates** with **low false positive rates**.  
- The model is highly effective in both recall and precision across different classification thresholds.

---

### 🔍 3. Confusion Matrix


|                | **Predicted: No Churn** | **Predicted: Churn** |
|----------------|--------------------------|----------------------|
| **Actual: No Churn** | 220 | 8  |
| **Actual: Churn** | 19 | 120 |

**Interpretation:**
- The model correctly predicted **220 true negatives** and **120 true positives**.  
- Only **27 misclassifications** (19 false negatives + 8 false positives) out of the total sample indicate **very high accuracy**.  
- **False negatives (19)** — when churners are predicted as non-churners — are slightly higher than false positives, which aligns with the lower recall in the churn class.

---

### ✅ Overall Summary

- The churn prediction model demonstrates **strong generalization** with an **AUC of 0.97** and **weighted average F1-score of 0.93**.  
- It effectively captures both customer retention and churn patterns.  
- Future improvements can focus on **increasing recall for churn prediction** (e.g., through feature engineering, class weighting, or threshold tuning) to minimize missed churners.

