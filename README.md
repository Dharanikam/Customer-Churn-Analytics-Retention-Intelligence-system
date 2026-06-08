# E-Commerce Churn Prediction + Live Power BI Dashboard

End-to-end analytics + ML project: SQL → Python (pandas, scikit-learn) → Power BI → deployed insight.  
Shows which customers are likely to churn this month, estimates revenue impact, and recommends actions.

> **Why this wows:** Full analyst → ML → BI pipeline in one project.

---

## 🎯 Business Problem

E-commerce companies lose significant revenue when customers stop buying.  
This project:

- Identifies customers at risk of churn this month
- Estimates the revenue impact of losing them
- Recommends targeted retention actions

**Business impact:**  
> "This model can save **₹X** in revenue by targeting **Y** high-risk customers with personalized retention campaigns."

*(Replace X and Y with your actual numbers from the project)*

---

## 🛠 Tools & Technologies

- **SQL**: Data extraction & initial analysis
- **Python**: `pandas`, `scikit-learn` (Logistic Regression / Random Forest)
- **ML**: Churn prediction model (binary classification)
- **RFM Segmentation**: Recency, Frequency, Monetary analysis
- **Power BI**: Live dashboard showing churn risk, revenue impact, and actions
- **GitHub**: Project hosting & portfolio

---

## 📊 Project Pipeline

1. **Data & Cleaning**
   - Used a public e-commerce dataset (Kaggle's "Online Retail" dataset)
   - Cleaned and analyzed the data in Python (`pandas`)

2. **RFM Segmentation**
   - Computed:
     - **Recency**: days since last purchase
     - **Frequency**: number of purchases
     - **Monetary**: total spend
   - Segmented customers based on RFM scores

3. **Churn Prediction Model**
   - Built a churn prediction model using `scikit-learn`:
     - Logistic Regression or Random Forest
   - Predicted churn probability for each customer

4. **Export & Power BI Integration**
   - Exported model predictions back to a table
   - Connected predictions to Power BI

5. **Dashboard**
   Built a live Power BI dashboard with:
   - "Customers at risk this month"
   - Revenue impact of churn
   - Recommended retention actions

---

## 📁 Repository Structure

```text
ecommerce-churn-prediction-powerbi/
├─ data/
│   └─ raw/\ or sample data + link to Kaggle
├─ notebooks/
│   ├─ 01_sql_extraction_or_eda.ipynb
│   ├─ 02_rfm_segmentation.ipynb
│   ├─ 03_churn_model_training.ipynb
├─ models/
│   └─ churn_model.pkl (or similar)
├─ powerbi/
│   └─ churn_dashboard.pbix
├─ README.md
├─ requirements.txt
```

---

## 🔍 Key Insights & Results

*(Replace with your actual findings)*

- **Churn rate**: ~X% of customers are likely to churn this month
- **High-risk customers**: Y customers identified
- **Revenue at risk**: ₹Z
- **Best model**: Logistic Regression / Random Forest with accuracy = X%
- **Top predictors of churn**: recency, frequency, monetary (RFM features)

---

## 📈 Power BI Dashboard Highlights

The dashboard includes:

1. **Customers at Risk This Month**
   - List of high-risk customers with churn probability
2. **Revenue Impact**
   - Total revenue at risk if these customers churn
3. **Recommended Actions**
   - Targeted retention strategies per customer segment


