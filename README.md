# Customer Churn Analysis

## Project Overview
This project analyzes telecom customer data in Power BI to find why customers leave and which groups are most at risk.

## Dataset
- Dataset: Telco Customer Churn (Kaggle)
- Records: 7,043
- Columns: 21

## Technologies Used
- Power BI Desktop
- Power Query
- DAX

## Project Tasks
1. Load the dataset into Power BI.
2. Change TotalCharges to a decimal number and replace the blank values with 0.
3. Create measures for Total Customers, Churn Rate and Monthly Revenue Lost.
4. Create a Tenure Group column (0-1 year, 1-3 years, 3+ years).
5. Compare churn by contract, payment method, tenure and internet service.
6. Build a matrix of churn by contract and internet service.
7. Build an interactive dashboard with slicers.

## Key Findings
- The churn rate is 26.54% (1,869 customers).
- Month-to-month contracts churn the most (42.71%).
- First-year customers churn at 47.44%.
- Electronic check users churn at 45.29%.
- Month-to-month customers on fiber optic are the riskiest group (54.61%).
- About 139.13K in monthly revenue is lost.

## Dashboard Preview
![Dashboard](Dashboard_1.png)

## Dashboard Features
- KPI cards for churn rate, lost revenue, total customers, average monthly charges and churned customers
- Churn rate by contract, tenure group, payment method and internet service
- Stayed vs churned donut chart
- Matrix with colour scale
- Slicers for Contract and InternetService

## Suggestions
- Offer discounts for moving to yearly contracts.
- Support customers more in their first year.
- Encourage automatic payments.
- Check price and service quality for fiber optic users.

## Learning Outcomes
- Cleaning data in Power Query
- Writing DAX measures with CALCULATE and DIVIDE
- Creating calculated columns
- Building a matrix with conditional colours

## Project Structure

```text
Customer-Churn-Analysis/
├── data/
│   └── telco_churn.csv
├── images/
│   └── Churn_Dashboard.png
├── Churn_Dashboard.pbix
└── README.md
```
