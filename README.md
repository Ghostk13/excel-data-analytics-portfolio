# Excel Data Analytics Portfolio

A growing collection of data analytics projects built in Microsoft Excel. Each project moves from a business question to cleaned data, analysis, a dashboard, and a recommendation.

Projects are organized into individual folders, each with its own documentation and supporting files.

---

## Projects

| Project | Description | Focus Areas | Links |
|---|---|---|---|
| **[Credit Card Default Risk and Customer Segments](project-4-credit-card-default-risk/README.md)** | Looks at default by education, marriage, sex, and age, and how credit limit relates to education. Headline: 22.1% of accounts defaulted; default was 19.2% for graduate school versus 25.2% for high school. | Power Query, Data Cleaning, PivotTables, Excel Dashboard, Business Recommendations | [Project README](project-4-credit-card-default-risk/README.md) · [Summary](project-4-credit-card-default-risk/Summary.md) · [Cleaning Log](project-4-credit-card-default-risk/Cleaning_Log.md) |
| *More projects coming soon.* | | | |

---

## Data Sources

Project 4 uses the UCI Machine Learning Repository dataset, Default of Credit Card Clients. Full citation is in the [Project 4 README](project-4-credit-card-default-risk/README.md#dataset).

---

## Skills and Tools

- **Data Cleaning and Preparation:** Decoding coded fields, renaming columns, setting data types, and handling undocumented values.
- **Power Query:** Importing, cleaning, reshaping, and adding calculated columns.
- **Data Analysis:** Comparing segments, testing how early behavior predicts outcomes, and checking for data leakage.
- **Data Visualization:** PivotTables, slicers, charts, and a KPI dashboard.
- **Formulas:** SUMIFS, COUNTIFS, XLOOKUP / INDEX-MATCH, and named ranges.
- **Documentation and Communication:** Writing up the question, method, findings, and limits in a structured way.

**Primary Tool:** Microsoft Excel

---

## Project Documentation

Each project folder can contain:

| File | Purpose |
|---|---|
| `README.md` | Project overview, business question, methodology, findings, and recommendation |
| `Summary.md` | Short overview of the project and its key takeaways |
| `Recommendations.md` | Practical recommendations and next steps |
| `Cleaning_Log.md` | Record of data preparation and cleaning steps |

---

## Approach to Analysis

Each project aims to:

- Understand the business question before analyzing the data.
- Prepare and examine the dataset to establish its quality and limits.
- Apply appropriate methods to find meaningful patterns.
- Check results so they are reliable.
- Translate findings into practical recommendations.
- Document the process so it can be reviewed.

---

## A Note on AI Assistance

I did the data cleaning, formatting, summary tables, PivotTables, and dashboard in Excel, and looked up formulas and methods on Google. AI (Claude) helped frame the business question, check and edit the write-up, and catch errors in the workbook. Those included an inverted credit-usage formula, a stray #VALUE! cell, misspelled labels, a mislabeled pivot sheet, an all-zero September leftover column, and undocumented negative bill amounts. The fixes were made in a corrected copy and are being checked in Excel. The conclusions and recommendations are mine.
