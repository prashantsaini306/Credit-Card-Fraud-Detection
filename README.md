
# Credit Card Fraud Detection

This project applies machine learning techniques to detect fraudulent credit card transactions.

## Contents
- `data/creditcard.csv` - dataset
- `notebooks/Credit_card_fraud_detection_project_ML.ipynb` - original notebook
- `src/model.py` - training script (run locally)
- `requirements.txt` - dependencies
- `artifacts/` - directory where trained model and scaler will be saved

## How to run (local)
1. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate    # on Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Run training:
   ```bash
   python src/model.py
   ```
3. After running, check `artifacts/` for saved model and scaler.

## Notes
- Dataset is highly imbalanced (fraud cases are rare).
- Logistic Regression with class weighting is used here, but you can try Random Forest, XGBoost, or Deep Learning.

## Publish to GitHub
1. Create a new repo at https://github.com/new (e.g., `Credit-Card-Fraud-Detection`).
2. From this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - credit card fraud detection project"
   git branch -M main
   git remote add origin https://github.com/prashantsaini306/Credit-Card-Fraud-Detection.git
   git push -u origin main
   ```
