# Customer Churn – Customer History Preparation

## 1. Project Overview

This project focuses on preparing customer history data for a Customer Churn Analysis task as part of the SWYNEX Technologies internship project.

The main objective is to inspect, clean, organize, and prepare customer history data for future analysis. The work was performed using Microsoft Excel.

## 2. Tools Used

- Microsoft Excel
- Excel formulas
- Filtering and sorting
- One-Hot Encoding
- Data validation and inspection

## 3. Dataset Description

The dataset contains 160 records with the following six columns:

| Column Name | Description |
|---|---|
| customer_id | Unique customer identifier |
| tenure_months | Number of months the customer has stayed |
| monthly_charge | Monthly amount charged to the customer |
| tickets | Number of support tickets raised |
| contract | Customer contract type |
| churn | Indicates whether the customer has churned |

Dataset details:
- Total records: 160
- Unique customers: 8
- Records per customer: 20
- Contract types: Annual, Monthly, Quarterly

The dataset used for this project is simulated data.

## 4. Missing Value Inspection

Missing values were checked across all six original columns using Excel.

The `COUNTBLANK` function was used to identify empty cells.

**Result:** No missing values were found in the dataset.

## 5. Duplicate Inspection

The dataset was checked for duplicate complete records.

**Result:** No duplicate complete records were found.

Repeated customer IDs were retained because each customer has multiple historical records. These records are important for customer history analysis.

## 6. Contract Type Encoding

The categorical `contract` column was converted into numerical binary columns using One-Hot Encoding.

Three new columns were created:

- `contract_annual`
- `contract_monthly`
- `contract_quarterly`

Excel IF formulas were used to assign 1 or 0 based on the customer's contract type.

The original `contract` column was preserved.

An encoding check was performed to ensure that exactly one of the three encoded columns has a value of 1 for each record.

## 7. Train-Test Split Plan

A proposed train-test split plan was documented for future analysis.

| Category | Records | Customers |
|---|---:|---:|
| Training set (75%) | 120 | 6 |
| Testing set (25%) | 40 | 2 |
| Total | 160 | 8 |

The proposed split is based on `customer_id` to prevent data leakage.

All records belonging to one customer should remain in the same group, either training or testing.

**Note:** This is only a proposed split plan. The actual train-test split was not performed.

## 8. Validation Results

Three validation cases were documented in the `Validation_Results` worksheet.

| Test ID | Test Case | Expected Result | Observed Result | Status |
|---|---|---|---|---|
| T01 | Normal input | Valid input | Valid input | PASS |
| T02 | Missing or empty input | Missing input detected | Missing input detected | PASS |
| T03 | Invalid contract | Invalid contract detected | Invalid contract detected | PASS |

The expected and observed results were recorded and compared in Excel. A screenshot of the validation results was added to the worksheet as supporting documentation.

These are selected validation cases and do not represent exhaustive testing.

## 9. Assumptions and Limitations

- The dataset is simulated and contains 160 records.
- The original customer IDs and churn values were preserved.
- Repeated customer IDs represent multiple historical records for the same customer.
- Contract type was encoded without removing the original column.
- The train-test split is documented as a plan and was not executed.
- No machine learning model was developed because the assigned task focused on customer history preparation.
- The dataset contains only eight unique customers, which limits its suitability for broader model evaluation.
- Only selected validation cases were documented.

## 10. Conclusion

This project demonstrates the preparation of customer history data for future Customer Churn Analysis.

The work includes dataset inspection, missing value checking, duplicate inspection, categorical data encoding, train-test split planning, and documentation of selected validation cases.

The prepared customer history dataset and project documentation provide a foundation for further customer churn analysis.
