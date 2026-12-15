# Loan Eligibility and Credit Risk Prediction App

An interactive Streamlit application that predicts whether a loan application is likely to be approved using a trained machine learning classifier.

**Live app:** https://nayyymhm3njf3emsekat7e.streamlit.app/

> This project predicts likely approval outcomes from historical loan application data. It is an educational demonstration and does not make real lending decisions or assess a borrower's ability to repay a loan.

## Overview

The app collects applicant demographic and financial information, prepares the input as a pandas DataFrame, and sends it to a serialized scikit-learn pipeline for prediction.

The repository includes:

- `app.py` — Streamlit interface and prediction workflow
- `models/loan_eligibility_model.pkl` — trained deployment model
- `notebooks/Loan_Eligibility_Credit_Risk_Prediction.ipynb` — data analysis, preprocessing, training, and evaluation
- `requirements.txt` — Python dependencies

## Features

- Interactive form for applicant and financial details
- Prediction for approved or not approved outcomes
- Streamlit interface with input validation and clear result messages
- Cached model loading for faster repeated predictions
- Graceful error handling when the serialized model cannot be loaded

## Model

Three classification models were trained and compared:

| Model | Accuracy | Approval precision | Approval recall | Approval F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.18% | 84.00% | 98.82% | 90.81% |
| Decision Tree | 73.98% | 81.93% | 80.00% | 80.95% |
| Random Forest | 81.30% | 83.70% | 90.59% | 87.01% |

The Logistic Regression model was selected as the deployed model because it achieved the highest test accuracy and approval-class F1-score in the evaluation.

### Applicant inputs

- Gender
- Marital status
- Number of dependents
- Education level
- Self-employed status
- Applicant income
- Co-applicant income
- Loan amount
- Loan term
- Credit history
- Property area

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/akuomaekehpg96640-prog/loan-eligibility-performance-app-.git
cd loan-eligibility-performance-app-
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the app

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit in your browser.

## Explore the analysis

Open the Jupyter notebook to review the complete workflow:

```bash
jupyter notebook notebooks/Loan_Eligibility_Credit_Risk_Prediction.ipynb
```

The notebook covers data exploration, preprocessing, feature preparation, model comparison, evaluation, and model selection.

## Technology stack

- Python
- Streamlit
- pandas
- NumPy
- scikit-learn
- joblib

## Limitations

- The target represents historical loan approval outcomes, not actual repayment or default behavior.
- Predictions reflect patterns and possible biases in the training data.
- Model output should not be used as an automated lending decision or as a substitute for professional credit assessment.
- The app does not provide explainability for individual predictions.

## Future improvements

- Add probability scores and confidence explanations
- Add SHAP or other model-explainability techniques
- Incorporate repayment and default data rather than approval labels only
- Improve fairness, threshold, and bias evaluation
- Add automated tests for the prediction workflow
- Expand input validation and improve the interface

## Author

Maintained by [akuomaekehpg96640-prog](https://github.com/akuomaekehpg96640-prog).

## License

A license has not yet been specified for this repository.
