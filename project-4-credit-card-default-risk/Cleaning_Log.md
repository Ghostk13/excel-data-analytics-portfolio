# Cleaning Log: Credit Card Default Risk

| Step | What was done | Why |
|---|---|---|
| Decode codes | Mapped EDUCATION, MARRIAGE, and SEX codes to labels from the UCI data dictionary | Readable charts and pivots |
| Rename columns | Replaced generic headers with descriptive names | Columns are clear to anyone reading the workbook |
| Currency format | Formatted limit, bill, and payment amounts as NT$ | Amounts read as money, not plain numbers |
| Status codes | Built a lookup tab for PAY_0, PAY_2 to PAY_6 | The source describes the codes only loosely |
| PAY_1 | Noted that no PAY_1 column exists | Avoids confusion about a missing month |
| Unknown codes | EDUCATION 4 grouped as "Other"; EDUCATION 0, 5, 6 as "Unknown"; MARRIAGE 0 and 3 as "Other" | Matches the categories in the workbook tables |
| Power Query | Used for most cleaning and formatting | Repeatable, auditable steps |
| Negative bills | Left as provided: about 3,900 negative BILL_AMT values kept unchanged | Source values not altered; likely overpayments |
