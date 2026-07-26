# Predicting Heart Disease Risk with Logistic Regression

This is a statistical analysis investigating the effects of gender, age, heart rate, and resting blood pressure on the risk of heart disease. 

## Key Findings
- All four factors (**gender, age, max heart rate, resting blood pressure**) were statistically significant predictors of heart disease (likelihood ratio tests, p < 0.05).
- **Being male was associated with a substantially higher likelihood of heart disease than being female**, even after controlling for age, max heart rate, and resting blood pressure.
- Resting blood pressure showed a significant interaction with gender: **higher resting BP raised heart disease risk more sharply in women than in men.**
- **Higher max heart rate** was associated with **lower risk of heart disease**
- **Higher age and higher resting BP** were associated with **higher risk of heart disease**

## Approach
I. Data: Combined heart disease dataset of 918 entries (Cleveland, Hungarian, Switzerland, VA, and Statlog Heart sources) via Kaggle/UCI Machine Learning Repository.  

II. Exploratory analysis: Bar charts and mosaic plots to examine gender vs. heart disease; boxplots for age, resting BP, and max heart rate against outcome.  

III. Modeling and Assessment:  
1. Simple logistic regression (gender only) tested via likelihood ratio test against a null model.  
2. Stepwise regression (AIC-based) to select the best-fitting multivariate model from all four predictors.
3. Diagnostics: empirical logit plots (linearity), variance inflation factors (multicollinearity), Cook's distance/leverage (influential points): one high-leverage outlier was identified and removed.
4. Interaction terms tested via nested model comparison (likelihood ratio tests) to check whether age, max heart rate, or resting BP affect risk differently by gender.

**Final model: Logistic regression with all four main effects combined with resting BP × gender interaction term, selected as the best fit.**

IIII. Model Interpretation and Discussion: Key findings were as shown in earlier sections. 

## Limitations
1. Data collection methodology was not fully documented for all datasets.
2. Gender imbalance in the sample (725 male, 193 female) may affect the reliability of gender-specific estimates.

## Full Report
This project began as a statistics course's final project. The [full write-up](https://unsunnysideup.github.io/heart-disease-prediction-logistic-regression/) includes complete hypothesis tests, model summaries, and diagnostic plots for full statistical details.