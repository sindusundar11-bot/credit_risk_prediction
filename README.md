# Credit Risk Prediction and Model Explainability Using SHAP

This project analyzes credit default risk using the UCI Default of Credit Card Clients dataset. The goal is to build a strong predictive baseline and then explain the model’s decisions using SHAP, which is essential for trust, transparency, and responsible credit scoring.

The workflow includes:

- Preprocessing and feature preparation  
- Model training using Random Forest and XGBoost  
- Baseline performance evaluation  
- Global SHAP interpretation  
- Individual SHAP explanations for three contrasting cases  
- Comparison between SHAP feature importance and Gini importance  

All required plots, notebook code, and write-ups are included.

---

# Section 1: Baseline Model Performance

The dataset includes 30,000 customers and 24 predictors covering repayment history, bill amounts, repayment amounts, demographics, and credit limits. These variables are typical in financial risk modeling.

Two models were trained:

## 1. Random Forest
Captures non-linear interactions and is robust for tabular data.

## 2. XGBoost
A high-performance gradient-boosting model widely used in industry.

A stratified 80/20 train test split was applied. All numeric variables were standardized to support explainability and ensure consistent behavior across tree-based methods.

### Model Performance

| Model | AUC | F1 Score | Precision | Recall |
|-------|------|-----------|------------|---------|
| Random Forest | 0.7616 | 0.4697 | 0.6406 | 0.3708 |
| XGBoost | 0.7767 | 0.4668 | 0.6531 | 0.3632 |

AUC is the primary performance measure for credit risk. XGBoost achieved the highest score and was selected for SHAP analysis.

---

# Section 2: Global SHAP Interpretation

SHAP was applied to the XGBoost model to understand which features influenced predictions most consistently.

### Main Insights From the SHAP Summary Plot

1. PAY_1 (most recent repayment status) is the strongest indicator of default risk.  
2. PAY_2 and PAY_3 show the same pattern, confirming that recent repayment history drives risk.  
3. LIMIT_BAL has an inverse relationship with default risk. Higher limits often reflect lower financial stress.  
4. Bill amounts and repayment amounts contribute meaningfully, capturing ongoing debt pressure.  
5. Demographic variables contribute very little, which is desirable for fairness and regulatory compliance.

### SHAP Bar Plot (Mean Absolute Importance)

This confirms the dominance of payment-related features and highlights repayment amounts as meaningful contributors that Gini importance sometimes underweights.

---

# Section 3: Individual SHAP Explanations (Three Customer Cases)

To understand individual decision logic, three cases were selected: one false positive, one false negative, and one correct prediction.

## 1. False Positive Case
The model predicted default, but the customer actually repaid.  
The SHAP force plot shows that late repayment signals (PAY_1 to PAY_3) strongly pushed the prediction toward default. The customer’s eventual good behavior was not reflected in recent months, which explains why the model flagged them as risky.

## 2. False Negative Case
The model predicted non-default, but the customer eventually defaulted.  
The repayment history looked cleaner than typical defaulters, and financial variables such as credit limit and bill amounts pushed the prediction toward the safer class. The model underestimated the risk because short-term stability masked upcoming financial stress.

## 3. Correctly Predicted Case
In this case, high-risk repayment behavior and financial burden all aligned with the final default prediction.  
The SHAP plot clearly shows that the prediction was driven by the same dominant features identified in the global SHAP analysis.

### Purpose of These Case Studies

These examples reveal:

- Why certain misclassifications happen  
- How repayment behavior dominates decision outcomes  
- Where the model is conservative and where it is blind  
- Whether predictions behave consistently across individuals  

These analyses are required for model transparency and explainability standards.

---

# Section 4: SHAP vs Gini Importance Comparison

Gini importance reflects how often features are used in tree splits. SHAP importance reflects how much each feature changes predicted risk.

### Where They Agree

Both methods highlight the same top predictors:

1. PAY_1  
2. PAY_2  
3. PAY_3  

This is expected because repayment history is the central driver of creditworthiness.

### Where They Differ

Gini importance can overvalue features with many possible split points, such as LIMIT_BAL and some bill amount variables.

SHAP gives a more consistent and stable ranking because it measures actual changes in model output rather than split structure. It also assigns higher importance to repayment amounts, which makes sense because these reflect financial effort and burden.

### Regulatory and Fairness Implications

SHAP is more appropriate for credit scoring because:

- It gives local explanations for individual predictions  
- It avoids structural biases in tree-based importance  
- It provides consistent, additive, auditable reasoning  

Gini importance alone is not sufficient for explainability in regulated environments.

---

# Section 5: Conclusion

This project delivers a full modeling and interpretability workflow for credit risk analysis.

Key achievements:

- Built two strong baseline models and selected XGBoost based on AUC  
- Applied SHAP for global and individual explainability  
- Analyzed three customer cases to illustrate model behavior  
- Compared SHAP importance with Gini importance and discussed implications  
- Ensured transparency, interpretability, and fairness in the final model  

This combination demonstrates a complete, responsible, and well-justified credit risk modeling solution.
