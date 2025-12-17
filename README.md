
# 📊 Student Performance Prediction Using Multiple Linear Regression

## Overview
This project applies **Multiple Linear Regression** to analyze how study habits, prior academic performance, sleep, and extracurricular participation influence a student’s overall **Performance Index**. Using a dataset of **10,000 student records**, the model demonstrates strong predictive accuracy while remaining interpretable and statistically sound.

The goal of this project is not only to predict performance but also to **quantify the impact of each contributing factor**.

---

## Dataset Description
The dataset contains 10,000 observations with the following variables:

| Feature | Description |
|------|------------|
| Hours_Studied | Total number of hours spent studying |
| Previous_Scores | Historical academic performance score |
| Extracurricular_Activities | Participation in extracurriculars (Yes = 1, No = 0) |
| Sleep_Hours | Average hours of sleep per day |
| Sample_Question_Papers_Practiced | Number of practice exams completed |
| Performance_Index | **Target variable** representing student performance |

No missing values were present, and all variables were correctly typed and preprocessed prior to modeling.

---

## Modeling Approach
- **Model Type:** Ordinary Least Squares (OLS) Multiple Linear Regression  
- **Train/Test Split:** 70% training, 30% testing  
- **Libraries Used:** pandas, statsmodels, scikit-learn  

The regression model estimates the relationship between student behaviors and performance while holding other factors constant.

---

## Key Results

### Overall Model Performance
- **R²:** 0.989  
- **Adjusted R²:** 0.989  
- **RMSE (Test Set):** ~2.02  
- **F-statistic p-value:** < 0.001  

The model explains approximately **99% of the variance** in student performance and generalizes extremely well to unseen data.

---

## Coefficient Interpretation

| Predictor | Coefficient | Interpretation |
|---------|------------|----------------|
| **Previous_Scores** | 1.0155 | Each additional point in prior academic score increases predicted performance by ~1.02 points, holding other variables constant. |
| **Hours_Studied** | 2.8590 | Each additional hour of studying is associated with an increase of ~2.86 points in performance. |
| **Sleep_Hours** | 0.4797 | More sleep contributes positively, with nearly half a point increase per additional hour. |
| **Sample_Question_Papers_Practiced** | 0.1904 | Practice exams have a smaller but statistically significant positive effect. |
| **Extracurricular_Activities** | 0.5817 | Participation in extracurricular activities adds ~0.58 points on average. |
| **Intercept** | -33.84 | Baseline value when all predictors are zero (included for mathematical completeness). |

All predictors were statistically significant (**p < 0.001**).

---

## Diagnostic Checks & Assumptions

The model satisfies the key assumptions of linear regression:
- **Normality of Residuals:** Supported by Omnibus and Jarque–Bera tests  
- **Independence:** Durbin–Watson ≈ 2.03  
- **Multicollinearity:** Condition number ≈ 453 (acceptable)  
- **Homoscedasticity:** No evident residual variance patterns  

These diagnostics indicate a **well-specified and reliable model**.

---

## Interpretation & Insights
- Prior academic performance is the strongest predictor of future performance.
- Study effort provides a meaningful secondary contribution.
- Lifestyle and behavioral factors (sleep and extracurricular activities) show consistent positive effects.
- The high R² suggests the dataset is highly structured, which is useful for modeling demonstrations but may limit real-world generalization.

---

## Conclusion
This project demonstrates how Multiple Linear Regression can be used to:
- Accurately predict student performance
- Interpret the influence of academic and behavioral factors
- Produce statistically valid and explainable results

The final model achieves **high predictive accuracy** with a low prediction error, making it a strong example of applied regression analysis.

---

## Next Steps
Potential extensions include:
- Ridge and Lasso regression
- Variance Inflation Factor (VIF) analysis
- Feature interaction terms
- Deployment as a scikit-learn pipeline
