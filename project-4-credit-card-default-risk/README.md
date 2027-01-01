# Credit Card Default Risk and Customer Segments

## Business question
Which customer segments are most likely to fall behind on payments, and how should a bank set credit limits and review thresholds for each one?

## Headline finding
Customers with two or more late months in the six-month payment window default at 52.8%, compared with 15.0% for everyone else. They are 19% of accounts but produce 45% of defaults. A review trigger after the second late month would put attention where default risk is concentrated.

## Dataset
Default of Credit Card Clients, UCI Machine Learning Repository. 30,000 Taiwanese credit card accounts from 2005, in New Taiwan dollars.
https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

*An analytics exercise on historical data. It is not current customer behavior and not lending advice.*

## Questions answered
- What share of customers default next month, and how does that vary by credit limit, age, and education?
- How well does six months of payment history predict default?
- Which segments carry the most risk per dollar of credit extended?

## Data cleaning and rules
- **Decoded coded fields:** Mapped the numeric codes in the source to their labels using the UCI data dictionary, so charts show readable categories (for example, EDUCATION 1 becomes Graduate School and SEX 2 becomes Female).
- **Renamed columns:** Replaced the generic source headers with descriptive names that match what each column represents (for example, LIMIT_BAL became Credit Limit, and the default flag became Default Next Month), so the pivots and formulas are easy to read.
- **Currency formatting:** Formatted credit limit, bill amount, and payment amount columns, and the related charts, as currency (NT$).
- **Payment status codes (PAY_0, PAY_2 to PAY_6):** The file has no PAY_1 column. A lookup tab defines each status code.
- **Undocumented codes:** EDUCATION codes 0, 4, 5, and 6 are grouped as "Other/Unknown." The UCI documentation does not define 0, and lists 4 as "other" and 5 and 6 as "unknown." MARRIAGE code 0 is grouped the same way.
- **Late-month count:** Number of the six payment months with a status of 1 or higher. It uses only months before the default outcome, so there is no leakage.
- **Time period:** Results reflect 2005 accounts and are a method exercise.

## Workbook structure
1. **Raw:** Original data, unedited.
2. **Clean:** Power Query, used for most of the cleaning and formatting. Renamed columns, mapped codes to labels, set data types, and added age band, credit limit band, and late-month count.
3. **Lookups:** Code-to-label mappings with XLOOKUP or INDEX/MATCH.
4. **Calc:** SUMIFS and COUNTIFS for default rate by segment, with named ranges for inputs.
5. **Pivots:** Default rate by education, age band, credit limit band, and late-month count.
6. **Dashboard:** A simple Excel dashboard built on the pivot tables, with charts for default rate by credit limit band, education, and late-month count, plus KPI cells for overall default rate and the highest-risk segment.
7. **Notes:** Assumptions, data limits, and the recommendation.

## Key results
- Overall default rate: 22.1% (6,636 of 30,000)
- Default rate by late months: 0 months 11.7%, 1 month 29.8%, 2 months 38.8%, 6 months 70.3%
- Two or more late months: 52.8% default, 5,643 accounts (19%), 45% of all defaults
- Credit limit: NT$50,000 or less 31.8%; NT$50,000 to 100,000 25.8%; NT$100,000 to 200,000 19.5%; over NT$200,000 14.7%
- Education: high school 25.2%, university 23.7%, graduate school 19.2%
- Age: under 25 27.2%, 25 to 34 20.3%, 35 to 44 21.9%, 45 to 59 24.2%

## Recommendation
Customers with two or more late months default at 52.8%, compared with 15.0% for everyone else. The bank should add a review trigger after the second late month and consider lowering credit limits for accounts at NT$50,000 or less, where default is highest.

## Skills
Power Query, PivotTables and slicers, XLOOKUP / INDEX/MATCH, SUMIFS and COUNTIFS, data validation and conditional formatting, named ranges.

## Possible next steps
- Fit a simple predictive model and compare it with the late-month rule.
- Test whether the pattern holds in newer credit data.
