# FUTURE_DS_02
Telco_customer churn data analysis

 📊 Telco Customer Churn Analysis

## Project Overview

This project analyzes customer churn using SQL and Microsoft Excel to identify key factors influencing customer retention.

## Business Problem

Telecommunication companies lose customers due to various factors such as contract type, pricing, payment methods, and service usage.

The objective of this project was to identify patterns associated with customer churn and provide actionable recommendations to improve customer retention.

## Tools Used

- MySQL
- SQL
- Microsoft Excel
- Pivot Tables
- Data Visualization

## Business Questions

- How many customers have churned?
- Which contract type has the highest churn?
- Do monthly charges affect churn?
- Does customer tenure influence churn?
- Which payment methods experience the highest churn?
- Which internet service has the highest churn?
- Which contract type generates the highest average revenue?

## Dashboard

[WA_Fn-UseC_-Telco-Customer-Churn (Autosaved).csv](https://github.com/user-attachments/files/29471274/WA_Fn-UseC_-Telco-Customer-Churn.Autosaved.csv)
<img width="1298" height="717" alt="Screenshot 2026-06-29 172007 Telco_customer churn" src="https://github.com/user-attachments/assets/d4bc3377-0878-461c-966b-dac0208b40d4" />
 Excel workbook 
 
 [Telco_customer churn analysis- dashboard.xlsx](https://github.com/user-attachments/files/29471634/Telco_customer.churn.analysis-.dashboard.xlsx)



## SQL queries
[Query 1.csv](https://github.com/user-attachments/files/29471462/Query.1.csv)
Churn,Total_Customers
No,5174
Yes,1869
[Query 2.csv](https://github.com/user-attachments/files/29471472/Query.2.csv)
Contract,Total_Customers,Churned_Customers
Month-to-month,3875,1655
"One year",1473,166
"Two year",1695,48
[Query 3.csv](https://github.com/user-attachments/files/29471487/Query.3.csv)

Churn,Average_Monthly_Charge
No,60.79783533049865
Yes,73.9796682718031
[Query 4.csv](https://github.com/user-attachments/files/29471497/Query.4.csv)

Churn,Average_Tenure
No,37.5700
Yes,17.9791
[Query 5.csv](https://github.com/user-attachments/files/29471515/Query.5.csv)
PaymentMethod,Total_Customers,Churned_Customers
"Electronic check",2365,1071
"Mailed check",1612,308
"Bank transfer (automatic)",1544,258
"Credit card (automatic)",1522,232


[Query 6.csv](https://github.com/user-attachments/files/29471426/Query.6.csv)

InternetService,Total_Customers,Churned_Customers
DSL,2421,459
"Fiber optic",3096,1297
No,1526,113

[Query 7.csv](https://github.com/user-attachments/files/29471532/Query.7.csv)

Contract,Average_Monthly_Revenue
Month-to-month,65.93083870967742
"One year",64.58723693143246
"Two year",60.30501474926254

## Key Insights

- Month-to-month contracts experienced the highest customer churn.
- Customers with shorter tenure were more likely to leave.
- Higher monthly charges were associated with increased churn.
- Contract type strongly influenced customer retention.

## Recommendations

- Introduce loyalty programs for month-to-month customers.
- Encourage customers to switch to longer-term contracts.
- Review pricing strategies.
- Improve customer retention during the early stages of service.

## Author

Bandile
