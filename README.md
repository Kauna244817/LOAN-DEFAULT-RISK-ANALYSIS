# Loan Default Risk Analysis

SQL and Tableau analysis of loan defaults at a lender (601 loans, 24.3% default rate against a 12% target). Identifies the leading drivers of default and recommends loan approval requirements based on the findings.

## Business question

Horizon Financial Group issued over 600 personal loans across 2024 and 2025. About 1 in 4 defaulted, roughly double the company's 12% target. The VP of Risk asked what is driving defaults, so the findings can inform the credit scoring model and loan approval thresholds.

## Tools

- **SQL (MySQL):** joined the borrower and loan tables, built buckets with `CASE`, and calculated default rates
- **Python (pandas):** cross-checked the SQL results and ranked factors by correlation
- **Tableau:** dashboard of default rate by each factor
- **PowerPoint:** summary presentation of the process and findings

## Dashboard

<!-- Replace the file names below with your own screenshot names -->
![Dashboard overview](dashboard/dashboard-1.png)

## Approach

1. **Import and explore:** loaded the borrower and loan data, checked nulls and data types.
2. **Join:** combined the two tables on `borrower_id` into one table of 601 loans.
3. **Define default:** `defaulted = 1` for loans with status "Default" (146 loans). Current, Late and Paid Off loans are 0. This matches the roughly 1 in 4 rate in the brief.
4. **Segment:** built credit score, DTI, interest rate, income and tenure buckets in SQL, with total loans, total defaults and default rate for each.
5. **Correlate:** ranked the numeric factors against default. Days delinquent was left out because it is a result of default, not something known at approval.
6. **Combine:** held credit score fixed and tested whether each other factor still adds risk.

## Key findings

**Overall default rate: 24.29% (146 of 601 loans), against a 12% target.**

| Factor | Finding |
|---|---|
| Credit score | Strongest driver (r = -0.29). Default falls from 49.1% at 520-599 to 11.7% at 750+. |
| DTI ratio | DTI of 50+ roughly doubles default risk within almost every credit band (for example 59.5% against 31.0% at 520-599). |
| Interest rate | Rises from 13.2% default at 7-8.99% to 41.0% at 13%+, but mostly mirrors credit risk. |
| Income | Moderate effect, strongest below 40k (29.7% default against 20.0% at 80k-119.9k). |
| Job tenure | Under 2 years: 34.5% default, against 22.6% at 2+ years. |
| Loan purpose | Wedding loans are highest (32.1%), Medical lowest (20.6%). All purposes are above target. |
| Loan amount | No consistent effect. |
| Monthly repayment | 2,000+ defaults at 36.9% against 22.8%, partly a credit mix effect. A watch item only. |

## Recommendations

**Primary criteria**
- Credit score of 700 or above, and DTI below 50. Together they give a 10.2% default rate (19 defaults in 186 loans), under the 12% target, but they qualify only about 31% of the current book.

**Secondary flags (route to review, not automatic decline)**
- Interest rate of 13% and above
- Income under 40k
- Under 2 years employed
- Wedding loans

High-risk lending should continue under stricter criteria, so that low-risk loans make up a larger share of the book.

## Limitations

- The dataset is small (601 loans), and many combined groups hold fewer than 20 loans.
- Results are associations, not proof of cause.
- Thresholds were found in-sample and should be piloted before rollout.
- The data has no loss or recovery figures, so profitability was not tested.

## Repository contents

```
├── sql/             SQL queries for every analysis
├── tables/          Exported result tables
├── data/            Source data (if included)
├── dashboard/       Tableau workbook and screenshots
└── presentation/    PowerPoint summary
```

## How to reproduce

1. Load the borrower and loan tables into MySQL.
2. Run the queries in `sql/` in order: build the joined table, then each analysis.
3. Check that every grouped table totals 601 loans and 146 defaults.
