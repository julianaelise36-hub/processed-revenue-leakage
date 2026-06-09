# OR Revenue Leakage Detection

## What This Project Does
Predicts revenue leakage risk in operating room procedures using a synthetic 
clinical dataset. Revenue leakage in the OR — from equipment malfunctions, 
procedure delays, cost overruns, and undocumented complexity — costs health 
systems millions annually. This model identifies which cases are most at risk 
before they become write-offs.

## Why It Matters
Most revenue cycle analysts work downstream of the OR, catching leakage after 
it has already occurred. This project explores an upstream, predictive approach 
— flagging high-risk cases at the point of care using both structured data and 
unstructured incident report text.

## What I Built
- Generated a realistic 500-record synthetic OR dataset with clinical and 
  financial features including procedure type, surgeon, equipment status, 
  insurance provider, estimated vs. actual cost, and delay minutes
- Engineered features from unstructured incident report text using TF-IDF
- Handled class imbalance using stratified splits and class weighting
- Compared four classification models: Logistic Regression, Random Forest, 
  Gradient Boosting, and SVM using GridSearchCV hyperparameter tuning
- Evaluated models on ROC-AUC, precision, recall, and F1
- Visualized top 15 feature importances to identify key leakage drivers
- Demonstrated model deployment with joblib serialization

## Tools & Libraries
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## What's Next
- Incorporate real CPT/ICD coding data to improve clinical specificity
- Add surgeon preference card deviation as a feature (a primary driver of 
  OR charge capture loss)
- Build a Streamlit dashboard for revenue integrity team use
