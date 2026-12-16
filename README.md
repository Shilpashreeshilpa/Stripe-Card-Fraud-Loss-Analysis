# Stripe Card Fraud Loss Analysis

## Project Overview

This project analyzes **1.85 million card transactions from 2019--2020**
to identify fraud patterns and understand potential financial losses.
The analysis uses Python, Pandas, NumPy, and Tableau to explore
transaction behaviour across spending categories, transaction amounts,
geography, time, and cardholder characteristics.

## Business Problem

Payment fraud can create financial losses and reduce customer trust. The
goal of this project is to examine transaction data, identify patterns
associated with fraudulent activity, and present findings that can help
a business investigate risk areas.

## Project Objectives

-   Examine transaction patterns across categories, amounts, locations,
    and time.
-   Clean and preprocess transaction data.
-   Create useful analytical features.
-   Explore differences between fraudulent and non-fraudulent
    transactions.
-   Communicate findings through a Tableau dashboard.

## Dataset

-   **Records analysed:** 1.85 million transactions
-   **Period:** 2019--2020
-   **Analysis areas:** Spending categories, transaction amounts,
    geography, time, and cardholder behaviour.

> Add the original dataset source and access instructions here. Do not
> upload confidential or restricted data to a public repository.

## Tools and Technologies

-   **Python** -- analysis and preprocessing
-   **Pandas** -- data cleaning and manipulation
-   **NumPy** -- numerical operations and feature engineering
-   **Tableau** -- interactive data visualization
-   **Jupyter Notebook** -- analysis workflow

## Project Workflow

### 1. Data Cleaning and Preprocessing

Prepared the transaction data for analysis by checking data quality,
handling required transformations, and organizing fields for further
analysis.

### 2. Feature Engineering

Created additional analytical features, including: -
Cardholder-to-merchant distance - Transaction hour - Cardholder age

### 3. Exploratory Data Analysis

Explored fraud patterns across: - Spending categories - Transaction
amounts - Geography - Transaction time - Cardholder behaviour

### 4. Tableau Dashboard

Built a Tableau dashboard to communicate the analysis visually.

**Dashboard screenshot:** Add your dashboard image to the repository
(for example, `Screenshots/Dashboard.png`) and then replace the
placeholder below with:

`![Stripe Fraud Analysis Dashboard](Screenshots/Dashboard.png)`

## Key Findings

Add the verified findings from your notebook and dashboard here. Where
possible, include exact figures and explain what each finding means for
the business. Avoid adding conclusions that are not supported by your
analysis.

Suggested format: - **Finding 1:** \[Insert measured result\] -
**Finding 2:** \[Insert measured result\] - **Finding 3:** \[Insert
measured result\]

## Business Recommendations

Add recommendations that directly follow from your verified findings.
For example, explain which transaction categories, time periods,
locations, or behaviours may deserve further monitoring based on the
analysis.

## Repository Structure

``` text
Stripe-Card-Fraud-Loss-Analysis/
├── README.md
├── Python/
│   └── Stripe_Fraud_Analysis.ipynb
├── Tableau/
│   └── Stripe_Fraud_Dashboard.twbx
└── Screenshots/
    └── Dashboard.png
```

Update the folder and file names above if your actual files use
different names.

## How to Use

1.  Clone or download this repository.
2.  Open the Jupyter Notebook in Jupyter Notebook or JupyterLab.
3.  Install the required Python libraries if they are not already
    available: `pandas`, `numpy`, and `jupyter`.
4.  Update the notebook's dataset path to point to your local copy of
    the dataset.
5.  Run the notebook cells in order.
6.  Open the Tableau workbook in Tableau Desktop or Tableau Public,
    depending on the workbook format and your Tableau access.

## Author

**Shilpa Shree S**

GitHub: https://github.com/Shilpashreeshilpa

------------------------------------------------------------------------

*Note: Replace the Key Findings and Business Recommendations
placeholders with results verified from your completed analysis before
publishing the repository. Also confirm the dataset's sharing terms
before uploading it.*
