# Bike Buyers — Customer Segmentation Analysis

## Project Overview
Exploratory Data Analysis of 1,000 bike buyers to identify 
which customer segments are most likely to purchase a bike, 
enabling data-driven marketing targeting.

## Business Problem
The business needed to understand what demographic and 
behavioural factors predict bike purchases to improve 
marketing efficiency and increase conversion rates.

## Tools Used
- Microsoft Excel (Data Cleaning, Excel Formulas, Pivot Tables, Dashboard)

## Dataset
- 1,000 customers (after removing 26 duplicates)
- 13 variables including age, income, gender, occupation,
  commute distance and cars owned
- Target variable: Purchased Bike (Yes/No)

## Methodology
1. Data cleaning — removed duplicates, fixed abbreviations
2. Feature engineering — created Age Group, Income Group,
   Commute Category using nested IF formulas
3. Exploratory Data Analysis — 5 Pivot Table analyses
4. Hypothesis testing — confirmed/rejected 5 hypotheses
5. Dashboard creation — interactive Excel dashboard

## Key Findings

| Variable | Finding | Strength |
|---|---|---|
| Cars Owned | 0 cars = 61.1% vs 4 cars = 35.6% | Strongest |
| Age Group | Middle Age leads at 55.7% | Strong |
| Commute Distance | Sweet spot at 2-5 miles (58.6%) | Strong |
| Gender | Only 1.5pp gap | Weak |
| Income | Only 5.6% difference | Weak |

## Key Insight
Behavioural factors (cars owned, commute distance) are 
stronger predictors than demographic factors (gender, income).
Customers with 0-1 cars and medium commutes are the 
highest-value target segment.

## Business Recommendations
1. Prioritise Middle Age (35-54) customers — 55.7% rate
2. Target 0-1 car households — practical transport buyers
3. Focus on medium commute (2-5 mi) messaging
5. Avoid gender-based targeting — only 1.5pp gap

## Dashboard Preview

<img width="1583" height="1213" alt="dashboard_screenshot" 
src="https://github.com/user-attachments/assets/2913019a-4788-479d-a5e2-83914fda28b1" />

## Files
- `Raw_DataSet.xlsx` — Raw DataSet
- `Analysis_with_Dashboard.xlsx` —  Cleaned dataset with 
   engineered features, PivotTables and 
   interactive dashboard
- `Bike_Purchase_Behaviour_Analysis_Report.docx` — Full written report
