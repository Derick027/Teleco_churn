# 📉 Telco Customer Churn Prediction

This project uses logistic regression to predict customer churn based on telecom usage data and customer attributes. The goal is to identify which customers are likely to cancel their subscription, enabling proactive retention strategies.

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

Install via:

```bash
pip install -r requirements.txt
