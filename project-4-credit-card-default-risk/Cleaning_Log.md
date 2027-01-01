# Cleaning Log: Credit Card Default Risk

| Step | What was done | Why |
|---|---|---|
| Decode codes | Mapped EDUCATION, MARRIAGE, and SEX codes to labels from the UCI data dictionary | Readable charts and pivots |
| Rename columns | Replaced generic headers with descriptive names | Columns are clear to anyone reading the workbook |
| Currency format | Formatted limit, bill, and payment amounts as NT$ | Amounts read as money, not plain numbers |
| Status codes | Built a lookup tab for PAY_0, PAY_2 to PAY_6 | The source describes the codes only loosely |
| PAY_1 | Noted that no PAY_1 column exists | Avoids confusion about a missing month |
| Unknown codes | Grouped EDUCATION 0, 4, 5, 6 and MARRIAGE 0 as "Other/Unknown" | Undocumented or "other" categories, kept separate and labeled |
| Duplicates | Checked ID column for duplicates: none found | Each row is one account |
| Missing values | Checked all columns: none found | No imputation needed |
| Late-month count | Counted months with status 1 or higher across the six payment columns | Uses only months before the default outcome |
| Power Query | Used for most cleaning and formatting | Repeatable, auditable steps |
