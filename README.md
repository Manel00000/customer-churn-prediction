# 📞 Customer Churn Prediction in Telecommunications

This project implements and compares various supervised classification models to predict **customer churn** (résiliation) for a telecommunications company. By identifying high-risk customers, the company can deploy targeted retention strategies and improve customer lifetime value.

---

## 🎯 Objectives
- **Predict churn:** Classify customers into Churn (will leave) vs No Churn (will remain).  
- **Identify key drivers:** Analyze feature importance to understand which factors most influence churn (e.g., service usage, contract type, tenure).  
- **Compare models:** Evaluate interpretability vs predictive performance to select the optimal model for business deployment.

---

## 🛠️ Methodology and Models
### Core Models Implemented
- **Logistic Regression:** Baseline statistical model, highly interpretable.  
- **Decision Tree:** Non-linear, intuitive model for understanding risk factor hierarchy.  
- **Random Forest:** Ensemble of decision trees, reduces overfitting, high predictive accuracy.

### Key Techniques
- Exploratory Data Analysis (EDA)  
- Data preprocessing: One-Hot Encoding, standardization, handling class imbalance  
- Model evaluation: Accuracy, Precision, Recall, F1-Score, AUC  
- Hyperparameter tuning: Grid Search / Random Search  

---

## 💻 Technologies & Libraries
- **Data Analysis:** pandas, numpy  
- **Machine Learning:** scikit-learn (Logistic Regression, Decision Tree, Random Forest, metrics)  
- **Visualization:** matplotlib, seaborn  
- **Advanced Tools:** imbalanced-learn (e.g., SMOTE)  

---

## 📂 Dataset Overview
Contains customer information, usage patterns, and service subscriptions.  

| Feature Type | Example | Description |
|--------------|--------|-------------|
| Target Variable | Churn | Binary: 1 = left, 0 = stayed |
| Contract / Tenure | tenure, Contract | Length and type of service contract |
| Billing | MonthlyCharges, TotalCharges | Financial commitment of the customer |
| Services | InternetService, PhoneService | Types of subscribed services |
| Demographics | Gender, SeniorCitizen, Dependents | Customer profile information |

*(Dataset not included in repository — sensitive data)*

---

## 🚀 Getting Started
### Prerequisites
- Python 3.x  
- Package manager like pip or conda  

### Installation
```bash
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
pip install -r requirements.txt
