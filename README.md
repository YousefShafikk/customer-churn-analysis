# 📊 Customer Churn Analysis — Telco Dataset

A comprehensive end-to-end data science project analyzing customer churn behavior for a telecommunications company. The project covers exploratory data analysis, predictive modeling, and actionable business strategy recommendations.

---

## 📌 Project Overview

Customer churn is one of the most costly challenges in the telecom industry. This project uses real-world Telco customer data to:

- Identify the key drivers of customer churn
- Build and evaluate machine learning models to predict churn
- Quantify the financial impact of churn
- Simulate retention strategy ROI

**Dataset:** IBM Watson Telco Customer Churn Dataset (~7,000 customers, 21 features)

---

## 🔍 Key Findings

| Insight | Detail |
|---|---|
| Overall churn rate | ~26.5% of customers churned |
| Highest-risk segment | Month-to-month, Fiber optic, short tenure, no support |
| Churn rate in high-risk group | ~73% |
| Estimated annual revenue loss | ~$1.45 Million USD |

---

## 🛠️ Technical Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Environment | Jupyter Notebook |

---

## 📁 Project Structure

```
Customer_Churn_Analysis/
│
├── Customer_Churn_Analysis.ipynb   # Main analysis notebook
├── README.md                       # Project documentation
└── data/
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Dataset (not included — see below)
```

> **Dataset:** Available publicly on [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) or IBM's Watson Analytics sample datasets.

---

## 🔬 Analysis Workflow

### 1. Data Preparation
- Identified and resolved `TotalCharges` data type issue (blank spaces → NaN)
- Applied domain-aware imputation: `TotalCharges = tenure × MonthlyCharges` (more accurate than median fill)
- Validated no duplicate records exist
- Binned tenure into business-meaningful groups (0–12, 13–24, 25–48, 49–60, 61–72 months)

### 2. Exploratory Data Analysis (EDA)
- Contract type distribution and churn rate per contract
- Tenure group analysis and early churn behavior
- Internet service and payment method breakdowns
- Identification of high-risk customer profiles

### 3. Predictive Modeling
- Feature engineering including `HighRiskCustomer` flag
- Compared **Logistic Regression** vs **XGBoost Classifier**
- Applied threshold optimization for recall maximization (identifying churners is critical)
- 5-fold cross-validated F1-score evaluation

### 4. Model Results

| Model | Accuracy | Recall | F1-Score |
|---|---|---|---|
| Logistic Regression ✅ | Higher | ~82% | Best |
| XGBoost | Competitive | Lower | Lower |

**Recommended Model:** Logistic Regression — best balance of recall, interpretability, and business applicability.

### 5. Feature Importance (XGBoost)

Top predictors of churn:
1. `Contract_Two year` — strongest retention factor
2. `Contract_One year` — strong retention factor
3. `InternetService_Fiber optic` — high churn risk
4. `HighRiskCustomer` — engineered feature, highly predictive
5. `TechSupport_Yes` — associated with retention
6. `OnlineSecurity_Yes` — associated with retention
7. `tenure` — longer tenure → lower churn
8. `InternetService_No` — lower churn risk

### 6. Business Strategy & Cost Simulation

| Strategy | Customers Targeted | Campaign Cost | Estimated Revenue Saved | Net Benefit |
|---|---|---|---|---|
| Early Customer Retention | 1,000 | $50,000 | $155,400 | **$105,400** |
| Support & Security Adoption | 800 | $32,000 | $111,888 | **$79,888** |

**Break-even:** Strategy 1 needs only 64 retained customers; Strategy 2 needs only 41.

---

## 💡 Business Recommendations

1. **Improve early customer experience** — New customers (0–12 months) churn the most; invest in onboarding
2. **Encourage long-term contracts** — Month-to-month customers are the highest churn risk
3. **Bundle support & security services** — TechSupport and OnlineSecurity are strong retention signals
4. **Investigate Fiber optic satisfaction** — Fiber users churn disproportionately; deeper CX research needed

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/customer-churn-analysis.git
cd customer-churn-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter

# Launch the notebook
jupyter notebook Customer_Churn_Analysis.ipynb
```

> Update the `dataset_path` variable in the notebook to point to your local copy of the dataset.

---

## 📬 Contact

Feel free to connect or reach out with questions or feedback.

**[Your Name]** — [LinkedIn](https://linkedin.com/in/YOUR_PROFILE) | [GitHub](https://github.com/YOUR_USERNAME)
