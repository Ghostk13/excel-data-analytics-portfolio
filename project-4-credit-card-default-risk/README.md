# Credit Card Default Risk and Customer Segments (Excel)

An analytics project on 30,000 credit card accounts to identify which customer segments are most likely to fall behind on payments, and how a bank should set credit limits and review thresholds for each.

The project includes Power Query cleaning, decoded codes, renamed columns, currency formatting, PivotTables, formula-based default rates, and an Excel dashboard.

**Overall default rate: 22.1% (6,636 of 30,000 accounts)**

*Note: The figures below come from a separate calculation on the raw data. They have not yet been reproduced in the Excel workbook.*

### Where to Start

| If you want... | Open |
|---|---|
| A 1-minute overview | [Summary](Summary.md) |
| The full analysis | This README (keep scrolling) |
| What the bank should do | [Recommendations](Recommendations.md) |
| How the data was prepared | [Cleaning Log](Cleaning_Log.md) |

## Dashboard

![Excel dashboard: default rate by credit limit and education](screenshots/dashboard.png)

The dashboard shows the split of defaults (23,364 no, 6,636 yes), default by education, marriage, sex and age, and leftover balances over six months, with slicers for payment status and month.

---

## Business Question

**Which customer segments are most likely to fall behind on payments, and how should a bank set credit limits and review thresholds for each one?**

## Key Findings

| Factor | Finding |
|---|---|
| Late months (of six) | 0: 11.7% · 1: 29.8% · 2: 38.8% · 6: 70.3% |
| Two or more late months | 52.8% default, versus 15.0% for everyone else |
| Share of defaults | Accounts with two or more late months are 19% of accounts but 45% of defaults |
| Credit limit (NT$) | 50,000 or less: 31.8% · 50,000 to 100,000: 25.8% · 100,000 to 200,000: 19.5% · over 200,000: 14.7% |
| Education | High school: 25.2% · University: 23.7% · Graduate school: 19.2% |
| Age | Under 25: 27.2% · 25 to 34: 20.3% · 35 to 44: 21.9% · 45 to 59: 24.2% |

### Most Significant Finding: The Second Late Month

Default rises with each late month, but the largest gap in the split is at two or more late months. Accounts with two or more late months default at 52.8%, about 3.5 times the rate of the rest of the portfolio. Those accounts are 19% of the book and produce 45% of defaults.

This is an association in historical data, not proof that a review trigger would prevent defaults. The data does not show what happened after any intervention.

---

## Dataset

- **Records:** 30,000 credit card accounts
- **Period:** 2005 (Taiwan), amounts in New Taiwan dollars (NT$)
- **Data:** Credit limit, demographics, six months of payment status, bill and payment amounts, and default next month

**Source:** [UCI Machine Learning Repository: Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

See the [Cleaning Log](Cleaning_Log.md) for the documented preparation steps.

---

## Analysis Process

### 1. Data Cleaning and Preparation
- Decoded coded fields (for example, EDUCATION 1 to Graduate School, SEX 2 to Female) using the UCI data dictionary.
- Renamed columns to descriptive names that match what each column represents.
- Formatted credit limit, bill, and payment amounts, and related charts, as currency (NT$).
- Built a lookup tab for the PAY_0, PAY_2 to PAY_6 status codes. The file has no PAY_1 column.
- Grouped undocumented EDUCATION codes (0, 4, 5, 6) and MARRIAGE code 0 as "Other/Unknown."
- Used Power Query for most of the cleaning and formatting.

### 2. Analysis
- Built the late-month count from the six payment status columns, using only months before the default outcome.
- Default rates and segment breakdowns were calculated from the raw data in a separate check. Reproducing them in the Excel workbook with PivotTables and IF / COUNTIFS formulas is pending.

### 3. Dashboard
- Built a simple Excel dashboard on the pivot tables, with KPI cells and charts.

---

## How AI Was Used

I did the data cleaning, formatting, and dashboard in Excel, and looked up formulas and methods on Google. AI (Claude) helped frame the business question, draft the recommendation wording, and run a separate calculation of the default rates on the raw data. The conclusions and recommendations are mine.

---

## Recommendations

Customers with two or more late months default at 52.8%, compared with 15.0% for everyone else.

1. Add a review trigger after the second late month.
2. Consider lower credit limits for accounts at NT$50,000 or less, where default is highest.
3. Test the rule on newer data before relying on it.

---

## Limitations

- The data is from 2005 and describes one portfolio in one country. Results are a method exercise, not current lending advice.
- Default is measured as next month's outcome, so the analysis does not show the effect of any intervention.
