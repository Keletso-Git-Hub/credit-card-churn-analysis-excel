# credit-card-churn-analysis-excel
Excel analysis of credit card customer churn to identify attrition patterns and at-risk customers.

This Excel workbook analyses customer churn at AfriProsper Bank. AfriProsper Bank is a fictitious bank.

Dataset used:
https://huggingface.co/datasets/Ronney007/sssc/blob/main/README.md

Dataset Description
The dataset contains 10,127 rows and 23 columns.

Dataset Dictionary
`CLIENTNUM`: Customer’s unique numerical identity assigned by the bank.
`Attrition_Flag`: Whether the customer Churned or Stayed with the bank.
`Customer_Age`: The customer’s age.
`Customer_Age_Range`: The customer’s age range (derived during analysis from Customer_Age).
`Gender`: The customer’s gender.
`Dependent_count`: The number of people that depend on the customer.
`Education_Level`: The customer’s highest academic qualification.
`Marital_Status`: The customer’s Marital Status.
`Income_Category`: The customer’s Income category.
`Card_Category`: The type of card that the customer uses.
`Months_on_book`: The number of months a customer has had a relationship with the bank.  
`Total_Relationship_Count`: The total products a customer has with the bank.
`Months_Inactive_12_mon`: The number of months a customer was inactive in the past 12 months.
`Contacts_Count_12_mon`: The number of times a customer contacted the bank in the past 12 months.
`Credit_Limit`: The customer’s credit limit.
`Total_Revolving_Bal`: The total debt across all of the bank’s credit accounts that the customer owes.
`Avg_Open_To_Buy`: The average amount of unused credit available on a customer’s credit card over the last 12 months.
`Total_Amt_Chng_Q4_Q1`: The ratio of change in a customer’s total transaction amount from the first Quarter (Q1) to the fourth Quarter (Q4).
`Total_Trans_Amt`: Total Transaction Amount is the total monetary value made by the customer over the past 12 months.
`Total_Trans_Ct`: Total Transaction Count is the total number of transactions a customer has made over the last 12 months.
`Total_Ct_Chng_Q4_Q1`: Change in Transaction Count over Q4 and Q1.
`Avg_Utilization_Ratio`: The Average of the credit utilization ratio.

Helper Column:
`Duplicates`: Checks duplicates.

Worksheets
BankChurners: The original dataset.
BankChurners_Copy: Analysis copy: split, cleaned, Naïve Bayes columns removed, Customer_Age_Range added.
Behaviour_Table_Pivot_Table: This is where I linked the Behaviour_Table to all the data in the Dashboard.
Pivot_Table: All Pivot Tables are here, and they are linked to the Dashboard.
Behaviour_Table: All the customer behaviour information, linked to the Dashboard.
Dashboard: Interactive dashboard with KPIs, charts, and slicers summarising customer churn.

How to use
Use the slicers to filter whichever information that you need. The KPIs and Customer Behaviour table will update relative to the information that you choose. Clear the slicers to return to the overall results.

Methodology
I used Microsoft Excel Version 2612 (Build 20729.20116 Click-to-Run) to clean, analyse, and present the dataset.

First, I created a copy of the original BankChurners worksheet to preserve the raw data. Then I separated the copied data into individual columns using the Text to Columns tool.
The two `Naïve_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12` columns were removed from the analysis copy as they are pre-calculated model predictions, not original customer attributes, and would leak the target variable.

Data quality checks were performed in Excel. =COUNTIF() was used to check for duplicate CLIENTNUM values and =COUNTBLANK() was used to check for missing values across all columns. No duplicates or missing values were found in the 10,127 records.

Some numerical values were stored as text because they used a full stop as the decimal separator, for example 1.42. I used the Find and Replace tool to replace the full stop with a comma, for example 1,42, so that Excel would recognise the values as numbers. I have done this for the following columns: Credit_Limit, Total_Amt_Chng_Q4_Q1, Avg_Utilization_Ratio, and Avg_Open_To_Buy.

I used PivotTables to summarise the data and calculate the key performance indicators, including total customers, churn rate, average credit limit, and average utilization ratio. I connected Slicers to the PivotTables to allow the Dashboard to be filtered interactively by customer demographics and behaviour. I used Freeze Panes to keep headings visible while scrolling through the data. I used Filter to spot-check segments before pivoting.

Excel tools used:
- Text to Columns
- Find and Replace
- PivotTable
- Slicer
- Freeze Panes

Excel formulae used:
- =COUNTIF()
- =COUNTBLANK()

Problem Statement
AfriProsper Bank is losing credit card customers to churn. Management does not have a clear view of the overall churn rate, or which demographic and behavioural groups are most likely to leave. This workbook analyses 10,127 customers to measure churn and identify the characteristics of churned customers compared to retained customers.

Motivation
Understanding churn will help the bank identify high-risk customers early, based on factors such as income category, card category, inactivity, and transaction behaviour. Retaining existing customers protects revenue and profitability, as acquiring new customers is more costly. The interactive dashboard allows management to filter customers by demographics and behaviour to target retention efforts where they are needed most.

Key Findings
Total Customers: 10,127
Churn Rate: 16.07%
Average Credit Limit: 8,631.95
Average Utilization Ratio: 0.27

`Gender`
Female customers churned the most, with a churn rate of 17.36%, vs. 14.62% churn rate for male customers. There are 5,358 female customers, which is 52.91% of customers.

`Customer_Age_Range`
Customers aged 40-49 churned the most, with a churn rate of 16.93%. 4,561 customers fall under the 40-49 age band, which is 45.04% of customers.

`Dependent_count`
Customers with 3 dependents churned the most, with a churn rate of 17.64%. 2,732 customers have 3 dependents, which is 26.98% of customers.

`Education_Level`
Customers with a Doctorate churned the most, with a churn rate of 21.06%. 451 customers have a doctorate, which is 4.45% of customers.

`Marital_Status`
Customers with an unknown marital status churned the most with a churn rate of 17.22%. 749 customers have an unknown marital status, which is 7.40% of customers.

`Income_Category`
Customers that fall under the income category of $120K+ have churned the most with a churn rate of 17.33%. 727 customers earn an income of $120K+, which is 7.18% of customers.

`Card_Category`
Customers with a platinum card churned the most with a churn rate of 25%. 20 customers have a platinum card, which is 0.20% of customers, 5 of the 20 customers have churned.

These are univariate churn rates; they do not control for overlap between segments.

License and Attribution
Source accessed via: https://huggingface.co/datasets/Ronney007/sssc/blob/main/README.md
Attribution: Credit is given to the original dataset creators and uploaders on Hugging Face. This workbook was created for educational and analytical purposes.
License: No specific license was stated on the Hugging Face dataset page accessed for this project. The dataset is therefore not redistributed as my own work, and all rights remain with the original owners.
Changes made: The data was copied, separated into columns, cleaned, and analysed in Microsoft Excel. Decimal separators were converted from full stops to commas in selected columns, and PivotTables, slicers, and a dashboard were created from the data.
