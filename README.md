
# Future Interns – Data Science and Analytics Internship

This repository contains my projects completed during the Future Interns Data Science and Analytics Internship.

## Task 1 – Business Sales Performance Analytics

### Objective
Analyze business sales data to identify revenue trends, top-performing products, regional performance, and payment preferences.

### Dataset
- 240 transactions
- 9 columns
- January–August 2024

### Key Results
- Total Revenue: 80,567.85
- Total Units Sold: 518
- Best Category: Electronics
- Best Region: North America
- Best Payment Method: Credit Card
- Top Product: Canon EOS R5 Camera

### Files
- Task_01_Sales_Analysis.ipynb
- cleaned_sales_data.csv
- revenue_by_category.png
- revenue_by_region.png
- revenue_by_payment.png
- top_5_products.png
- monthly_sales_trend.png

---

## Task 2 – Customer Retention and Churn Analysis

### Objective
Analyze customer data to identify churn patterns, understand customer behavior, and discover factors associated with customer retention.

### Dataset
- 7,043 customer records
- 21 columns
- Telco Customer Churn dataset

### Data Cleaning
- Checked missing values and duplicates.
- Converted TotalCharges into numeric format.
- Replaced 11 blank TotalCharges values with 0 because those customers had zero tenure.
- Preserved all 7,043 customer records.

### Key Results
- Total Customers: 7,043
- Customers Retained: 5,174
- Customers Churned: 1,869
- Overall Churn Rate: 26.54%
- Customer Retention Rate: 73.46%

### Important Insights
1. Month-to-month contracts had the highest churn rate (42.71%).
2. Customers with 0–12 months of tenure had a churn rate of 47.44%.
3. Electronic check users had the highest churn rate (45.29%).
4. Fiber optic customers had a churn rate of 41.89%.
5. Customers without technical support had a churn rate of 41.64%.
6. Customers without online security had a churn rate of 41.77%.
7. Customers who churned had higher average monthly charges (74.44).

### Files
- Task_02_Customer_Churn_Analysis.ipynb
- cleaned_customer_churn.csv
- customer_churn_analysis.png
- monthly_charges_churn.png
- churn_by_tech_support.png
- churn_by_online_security.png
- customer_churn_factors.png

---

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- Matplotlib

## Conclusion
These projects demonstrate practical data cleaning, exploratory data analysis, visualization, and business insight generation using Python.
