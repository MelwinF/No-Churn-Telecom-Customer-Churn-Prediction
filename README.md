# No-Churn-Telecom-Customer-Churn-Prediction
# 📡 No-Churn Telecom — Customer Churn Prediction

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0-189FDD?style=for-the-badge)](https://xgboost.readthedocs.io)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](LICENSE)

> **Project Ref:** PM-PR-0017 &nbsp;|&nbsp; **Client:** No-Churn Telecom &nbsp;|&nbsp; **Category:** Telecom – Churn Rate ML &nbsp;|&nbsp; **Team:** dm_team3

---

## 📌 Table of Contents

- [Business Context](#-business-context)
- [Project Goals](#-project-goals)
- [Repository Structure](#-repository-structure)
- [Dataset Schema](#-dataset-schema)
- [Tech Stack](#-tech-stack)
- [Setup & Installation](#-setup--installation)
- [Running the Notebook](#-running-the-notebook)
- [ML Models](#-ml-models)
- [Outputs & Deliverables](#-outputs--deliverables)
- [Key Insights](#-key-insights)
- [Security Notes](#-security-notes)
- [Team](#-team)

---

## 🏢 Business Context

**No-Churn Telecom** is an established telecom operator in India with over a decade in business. Due to increasing competition, the telecom industry has become highly competitive, making **customer retention a critical challenge**.

Despite initiatives such as tariff reductions and promotional offers, the company's **churn rate (percentage of customers switching to competitors) remains above 10%**.

To maintain a competitive edge, No-Churn Telecom is leveraging **Machine Learning** to identify churn patterns and design data-driven customer retention strategies.

---

## 🎯 Project Goals

| # | Goal |
|---|------|
| 1 | Identify the **key variables** influencing customer churn |
| 2 | **Predict** customers likely to churn |
| 3 | Generate a new variable **`CHURN_FLAG`**: `YES (1)` = High risk, `NO (0)` = Low risk |
| 4 | Help the **marketing team** target high-risk customers with personalised retention offers |
| 5 | Help **customer support** prioritise high-risk customers for proactive engagement |

---

## 🗂️ Repository Structure

```
no_churn_telecom/
│
├── 📓 notebooks/
│   └── Customer_Churn_Analysis.ipynb    ← Main deliverable (all tasks in one notebook)
│
├── 🔧 src/
│   ├── __init__.py
│   └── utils.py                          ← Reusable helpers: EDA, evaluation, persistence
│
├── ⚙️  config/
│   └── db_config.py                      ← DB connection settings (credentials via env vars)
│
├── 📊 data/
│   └── high_risk_customers.csv           ← Auto-generated: export for marketing team
│
├── 🤖 models/
│   ├── best_churn_model.pkl              ← Auto-generated: best serialised model
│   ├── scaler.pkl                        ← Auto-generated: feature scaler
│   └── label_encoders.pkl               ← Auto-generated: categorical encoders
│
├── 📈 reports/
│   └── figures/                          ← Auto-generated: all EDA & evaluation charts
│
├── .github/
│   └── workflows/
│       └── ci.yml                        ← GitHub Actions: lint + notebook validation
│
├── .env.example                          ← Template for environment variables
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 📋 Dataset Schema

**Source:** MySQL &nbsp;|&nbsp; **Database:** `project_telecom` &nbsp;|&nbsp; **Table:** `telecom_churn_data`

| Column | Type | Description |
|--------|------|-------------|
| `customer_id` | STRING | Unique identifier for each customer |
| `telecom_partner` | STRING | Telecom service provider name |
| `gender` | STRING | Customer gender (Male / Female) |
| `age` | INT | Age of the customer |
| `state` | STRING | State of residence |
| `city` | STRING | City of residence |
| `pincode` | INT | Residential postal code |
| `date_of_registration` | DATE | Date when customer joined |
| `num_dependents` | INT | Number of household dependants |
| `estimated_salary` | FLOAT | Estimated annual salary |
| `calls_made` | INT | Total number of calls made |
| `sms_sent` | INT | Total SMS messages sent |
| `data_used` | FLOAT | Total data consumed (GB) |
| `churn` | INT | 🎯 **Target** — `1` = Churned, `0` = Retained |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python 3.10+ |
| Database | MySQL 8.0 (via SQLAlchemy + mysql-connector-python) |
| Data Processing | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn, Plotly |
| Machine Learning | scikit-learn, XGBoost |
| Imbalance Handling | imbalanced-learn (SMOTE) |
| Model Persistence | joblib |
| Notebook | Jupyter |
| CI/CD | GitHub Actions |

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/no-churn-telecom.git
cd no-churn-telecom
```

### 2. Create and activate a virtual environment
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install all dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure database credentials

> ⚠️ **Never hard-code passwords in source files. Always use environment variables.**

```bash
# Option A — Export as environment variables
export DB_HOST=18.136.157.135
export DB_PORT=3306
export DB_USER=dm_team3
export DB_PASSWORD=<your_password>
export DB_SCHEMA=project_telecom

# Option B — Create a .env file (already in .gitignore, safe to use)
cp .env.example .env
# Then edit .env and fill in DB_PASSWORD
```

---

## 🚀 Running the Notebook

```bash
cd notebooks
jupyter notebook Customer_Churn_Analysis.ipynb
```

Run all cells **top to bottom**. The notebook is self-contained and will:
1. Connect to MySQL and pull the dataset
2. Perform full EDA with visualisations
3. Preprocess and engineer features
4. Train 3 ML models
5. Evaluate and select the best model
6. Generate `CHURN_FLAG` for every customer
7. Write predictions back to MySQL
8. Export high-risk customers to CSV

---

## 🤖 ML Models

Three models are trained and compared:

| Model | Training Strategy | Imbalance Handling |
|-------|------------------|--------------------|
| Logistic Regression | Scaled features | `class_weight='balanced'` |
| Random Forest | Raw features | SMOTE oversampling |
| **XGBoost** ⭐ | Raw features | SMOTE oversampling |

The **best model is auto-selected by ROC-AUC** and saved to `models/best_churn_model.pkl`.

### Evaluation Metrics Used
- Accuracy
- Precision / Recall / F1-Score
- ROC-AUC (primary metric)
- Confusion Matrix

---

## 📦 Outputs & Deliverables

| Output | Location | Description |
|--------|----------|-------------|
| Best model | `models/best_churn_model.pkl` | Serialised champion model |
| Scaler | `models/scaler.pkl` | Feature scaler (for LR inference) |
| Encoders | `models/label_encoders.pkl` | Categorical label encoders |
| Predictions table | MySQL: `churn_predictions` | Full dataset with CHURN_FLAG |
| High-risk export | `data/high_risk_customers.csv` | For marketing team |
| EDA charts | `reports/figures/` | 7 auto-generated visualisation files |

### CHURN_FLAG Values

| Flag | Label | Risk Segment | Probability |
|------|-------|-------------|-------------|
| `1` | `YES` | 🔴 High Risk | ≥ 60% |
| `1` | `YES` | 🟡 Medium Risk | 30–60% |
| `0` | `NO` | 🟢 Low Risk | < 30% |

---

## 💡 Key Insights

> _(Populate after running the notebook with your data)_

- **Churn Rate:** ~10%+ — moderate class imbalance handled with SMOTE
- **Short Tenure:** Customers within their **first year** have the highest churn risk
- **Low Usage:** Low `data_used`, `calls_made`, and `sms_sent` are strong churn predictors
- **Age:** Younger customers (< 25 years) show higher switching behaviour
- **Salary:** Lower-income customers are more price-sensitive and prone to churn

### Business Recommendations

| Team | Recommended Action |
|------|--------------------|
| 📣 Marketing | Target **High Risk** customers with personalised loyalty offers, data bundles, cashback |
| 📞 Customer Support | Proactively contact high-risk customers; prioritise their service tickets |
| 🛍️ Product | Introduce affordable entry-level plans for younger / lower-income segments |
| 🤝 Retention | Launch an early-engagement programme for customers in their **first 90 days** |

---

## 🛡️ Security Notes

- ✅ Database passwords are **never** stored in code
- ✅ Credentials are injected via **environment variables only**
- ✅ `config/.env` and `*.pkl` model files are in `.gitignore`
- ✅ `.env.example` provides a safe credential template for collaborators
- ✅ GitHub Actions CI runs on every push to validate code quality

---

## 👥 Team

| Role | Details |
|------|---------|
| Data Science Team | dm_team3 |
| Project Mentor | DataMites™ Solutions Pvt Ltd |
| Project Reference | PM-PR-0017 |

---

## 📄 License

This project is **proprietary and confidential**.
© 2018–2025 DataMites™ Solutions Pvt Ltd. All rights reserved.
No part of this project may be disclosed to a third party without prior written consent.

---

<p align="center">
  <em>Built with ❤️ by dm_team3 · No-Churn Telecom · PM-PR-0017</em>
</p>
