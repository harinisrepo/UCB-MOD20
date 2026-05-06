# UCB-MOD20
Capstone Assignment 20.1: Initial Report and Exploratory Data Analysis (EDA)
# Capstone Project – Module 23
## Exploratory Data Analysis and Baseline Modeling
### Research Question
Can we predict which semiconductor chips are likely to fail later testing or stress screening based only on data collected during early manufacturing tests?
---
### Dataset
The dataset contains early manufacturing test measurements for semiconductor chips along with a final pass/fail outcome from later testing or stress screening. The features primarily represent early electrical or process-related measurements, while the target variable indicates whether a unit ultimately passed or failed.
---
### Methods
#### Data Cleaning and Preparation
- Mixed data types were handled during import.
- Non-numeric features were excluded from baseline modeling.
- Features with all missing values or zero variance were removed.
- Remaining missing numeric values were imputed using the median.
- Features were standardized prior to model training.
#### Exploratory Data Analysis (EDA)
- The target variable distribution revealed strong class imbalance, with significantly more passing than failing units.
- Univariate analysis was performed on a subset of representative and model-important numeric features to examine feature distributions and variability.
- Feature-versus-target comparisons highlighted differences in early test measurements between passing and failing units.
- Correlation analysis among numeric features identified redundancy and potential multicollinearity.
---
### Baseline Model
A logistic regression model was trained as a baseline classifier using only early manufacturing test data. The data was split into training and testing sets, and feature scaling was applied due to the sensitivity of logistic regression to feature magnitude.
---
### Results
The baseline model achieved high overall accuracy due to the dominance of passing units. However, examination of the confusion matrix showed that while the model correctly classified most passing units, it failed to correctly identify failing units. All failing chips were misclassified as passing, indicating that the baseline model is biased toward the majority class and is not suitable for failure screening in its current form.
Feature importance analysis based on logistic regression coefficients identified a subset of early manufacturing features that strongly influenced model predictions, suggesting that some early test measurements contain useful signals related to downstream reliability.
---
### Limitations
- The dataset is highly imbalanced, limiting the model’s ability to learn failure patterns.
- Logistic regression assumes linear decision boundaries and may not capture complex relationships.
- Only numeric features were used in the baseline model.
---
### Next Steps
- Apply imbalance-aware techniques such as class weighting or resampling.
- Evaluate non-linear and ensemble models.
- Use failure-focused performance metrics (recall, precision) rather than accuracy alone.
- Refine feature engineering based on EDA and model insights.
---
### Files Included
- Jupyter Notebook(s) containing EDA and baseline modeling
- Data file is too large and cannot upload in Github seperately. Use this link to access the data: https://drive.google.com/file/d/1lCFD1b8nhE5uQu4IFH-d5Uc3pWF_cbYr/view?usp=sharing
- README.md

