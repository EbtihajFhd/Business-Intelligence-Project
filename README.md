# Telco Customer Churn & Retention Analysis

End-to-end Business Intelligence and predictive analytics project analyzing customer churn in the telecommunications sector using Python and Power BI.

## Project Overview
- **Dataset:** Telco Customer Churn (7,043 records, cleaned to 20 features)
- **Overall Churn Rate:** 26.54% (1,869 churned vs. 5,174 retained customers)
- **Average Tenure of Churned Customers:** 17.98 months
- **Estimated Monthly Lost Revenue:** $139,130.85

## Key Insights & Modeling
- Higher churn rates observed among **month-to-month** contracts (42.71%) and **electronic check** payment users (45.29%).
- Lack of add-on services such as **Online Security** and **Tech Support** is associated with higher churn among internet service customers.
- Built a **Logistic Regression** classification model (80/20 train-test split, ROC-AUC: **0.8416**, Churn Recall: **78%**) and segmented test customers into risk tiers (374 high-risk customers).
- Conducted a **What-If Simulation** estimating ~$2,410.57 in monthly revenue savings under a 10% churn reduction among high-risk customers.

## Repository Contents
- `BI_PROJECT.ipynb` — Data cleaning, exploratory data analysis (EDA), and predictive modeling notebook.
- `Telco_Churn_Analysis_Report.pdf` — Project analysis report.
- `BI_Project_ proposal_ presentation.pdf` — Project presentation slides.
- Power BI Dashboard — To be added upon receiving the clean dashboard file/visuals.
