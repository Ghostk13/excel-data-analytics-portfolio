# Credit Card Default Risk by Education and Customer Profile (Excel)

An Excel analysis of 30,000 credit card accounts. It looks at how default varies by education, credit limit, age, sex, and marriage status, and what a bank could do with those patterns.

The workbook has a cleaned data tab, summary tables for default and credit limit, PivotTables, and a dashboard.

**Overall default rate: 22.1% (6,636 of 30,000 accounts)**

### Where to Start

| If you want... | Open |
|---|---|
| A 1-minute overview | [Summary](Summary.md) |
| The full analysis | This README (keep scrolling) |
| What the bank should do | [Recommendations](Recommendations.md) |
| How the data was prepared | [Cleaning Log](Cleaning_Log.md) |

## Dashboard

![Excel dashboard: default by education, marriage, sex, age, and leftover balances](screenshots/dashboard.png)

The dashboard shows the split of defaults (23,364 no, 6,636 yes), default by education, marriage, sex, and age, and leftover balances over six months, with slicers for default payment next month and month.

---

## Business Question

**Which customer segments are most likely to default, and how does credit limit relate to education and other profile traits?**

## Key Findings

| Factor | Finding |
|---|---|
| Overall | 22.1% of accounts defaulted |
| Education | Default: graduate school 19.2% · university 23.7% · high school 25.2% |
| Education and credit limit | Average limit: graduate school about NT$213,000 · university about NT$147,000 · high school about NT$127,000 |
| Share of limit held by defaulters | Graduate school 16.1% · university 18.2% · high school 19.5% |
| Age | 21-30: 22.4% · 31-40: 20.4% · 41-50: 23.3% · 51-60: 25.2% · 61-70: 26.5% |
| Sex | Female 20.8% · male 24.2% |
| Marriage | Single 20.9% · married 23.5% |
| Balances | 75% to 81% of accounts in each education group had a balance during the six months |

### Most Significant Finding: Education May Suggest a Link to Limit and Default

The data may suggest that higher education goes with a higher average credit limit and a lower default rate. Graduate-school customers have the highest average limit and the lowest default rate, and high-school customers have the lowest limit and the highest default rate.

This is an association in historical data. The table does not show why it happens.

### A Hypothesis That the Data Does Not Support

One idea was that customers with more education are more comfortable carrying balances. The balance table does not show that. Between 75% and 81% of accounts in every education group had a balance, with no clear trend.

---

## Dataset

- **Records:** 30,000 credit card accounts
- **Period:** 2005 (Taiwan), amounts in New Taiwan dollars (NT$)
- **Data:** Credit limit, education, sex, marriage, age, six months of payment status, bill and payment amounts, and default next month

**Source:** [UCI Machine Learning Repository: Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

**Citation:** Yeh, I-C., & Lien, C. (2009). The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients. *Expert Systems with Applications*, 36(2), 2473-2480. Dataset: UCI Machine Learning Repository, Default of Credit Card Clients. https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

See the [Cleaning Log](Cleaning_Log.md) for the documented preparation steps.

---

## Analysis Process

### 1. Data Cleaning and Preparation
- Decoded coded fields (for example, EDUCATION 1 to Graduate School, SEX 2 to Female) using the UCI data dictionary.
- Renamed columns to descriptive names that match what each column represents.
- Formatted credit limit, bill, and payment amounts, and related charts, as currency (NT$).
- Grouped undocumented codes: EDUCATION 4 as "Other," and EDUCATION 0, 5, and 6 as "Unknown." MARRIAGE 0 and 3 are grouped as "Other."
- Used Power Query for most of the cleaning and formatting.
- Left the source values unchanged. About 3,900 bill amounts (BILL_AMT1 to BILL_AMT6) are negative, which is likely overpayments. They are kept as provided in the source data.

### 2. Summary Tables and PivotTables
- Built summary tables for default rate by education, marriage, sex, and age, and for credit limit by education.
- Used PivotTables to count defaults by education, marriage, sex, and age.
- Average credit limit is the group's total credit limit divided by the number of accounts in that group.

### 3. Dashboard
- Built a simple Excel dashboard on the pivot tables, with charts and slicers.

---

## How AI Was Used

I did the data cleaning, formatting, summary tables, PivotTables, and dashboard in Excel, and looked up formulas and methods on Google. AI (Claude) helped frame the business question, check and edit the write-up, and catch errors in the workbook. Those included an inverted credit-usage formula, a stray #VALUE! cell, misspelled labels, a mislabeled pivot sheet, an all-zero September leftover column, and undocumented negative bill amounts. The fixes were made in a corrected copy and are being checked in Excel. The conclusions and recommendations are mine.

---

## Recommendations

The main next step is more information, not a policy change yet.

1. **Collect more data on the groups.** Add income and employment, so the education pattern can be tested against what customers earn, not only how they are educated.
2. **Gather more data on under-represented groups.** Older customers (61 and over: 272 accounts) and customers with "Other" or "Unknown" education (468 accounts) are small groups, so their patterns are less reliable.
3. **Test the education pattern on newer data** before using it to set limits.

---

## Limitations

- The data is from 2005 and describes one portfolio in one country. Results are an analysis exercise, not current lending advice.
- Associations show patterns, not causes.
- The data has no income or employment fields, so education cannot be separated from income.
- Some groups are small or not representative: customers 61 and over (272 accounts), and "Other" or "Unknown" education (468 accounts), are too few to draw firm conclusions.
