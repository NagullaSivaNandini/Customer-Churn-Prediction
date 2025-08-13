# Customer Churn Prediction (ML)

This project predicts whether a customer will churn based on demographic, usage, and service-related data.

## Dataset
- **customer_churn_data.csv**: Contains customer details like Age, Gender, Tenure, MonthlyCharges, ContractType, InternetService, TechSupport, and Churn label.

## Model
- Random Forest Classifier
- Encodes categorical variables using Label Encoding
- Evaluates model performance with accuracy and classification report

## How to Run
```bash
pip install -r requirements.txt
python train_model.py
```

## Files
- `data/customer_churn_data.csv` - Dataset
- `train_model.py` - ML training script
- `requirements.txt` - Python dependencies
- `README.md` - Project documentation
