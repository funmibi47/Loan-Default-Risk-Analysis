# Loan Default Risk Analysis | SQL & Power BI

## 📌 Project Overview

This project explores factors associated with loan defaults by analysing borrower profiles and loan application data.

The objective was to identify patterns in borrower characteristics and loan attributes that may be associated with higher default rates.

SQL was used for data querying and analysis, while Power BI was used to create an interactive dashboard to communicate the findings.

## 🛠️ Tools & Technologies

- **SQL:** Data querying, joins, aggregations, CASE statements and calculating default rates.
- **Power BI:** Data visualisation, dashboard development and reporting.

## 🎯 Business Questions

The analysis focused on answering the following questions:

1. What is the overall loan default rate?
2. How does default rate vary across credit score ranges?
3. How does debt-to-income (DTI) ratio relate to loan defaults?
4. Which loan purposes have the highest default rates?
5. Does the average loan amount differ between defaulted and non-defaulted loans?
6. How does employment status relate to loan defaults?
7. Are borrowers with fewer years of employment more likely to default?

## 🔍 Analysis Performed

- Calculated the overall loan default rate.
- Joined the `loan_applications` and `borrower_profiles` tables using `borrower_id`.
- Grouped credit scores into ranges for comparison.
- Categorised DTI ratios into groups.
- Compared default rates across loan purposes.
- Analysed average loan amounts by default status.
- Examined employment status and employment tenure.

### Default Rate Calculation

```sql
(Defaulted Loans / Total Loans) * 100
```

## 📊 Key Findings

- Borrowers with credit scores between **520 and 599** recorded the highest default rate among the credit score groups analysed.
- Higher DTI ratios were associated with higher default rates.
- Wedding loans recorded the highest default rate among loan purposes, at approximately **32%**.
- Part-time borrowers had a higher default rate, while full-time borrowers accounted for more defaults overall.
- Borrowers with less than two years of employment recorded a higher default rate.

## 📈 Power BI Dashboard

The dashboard presents the findings through visualisations covering:

- Overall loan default metrics.
- Default rate by credit score range.
- Default rate by DTI ratio.
- Default rate by employment status.
- Default rate by employment tenure.
- Default rate by loan purpose.
- Average loan amount by default status.

<!-- Add your dashboard screenshot here -->
<!-- Example: ![Loan Default Risk Dashboard](images/dashboard.png) -->

## 📁 Project Files

| File | Description |
|---|---|
| `Loan Default Risk Analysis.sql` | SQL queries used for the analysis |
| `Risk.pbix` | Power BI dashboard |

## 💡 Conclusion

This project provided an opportunity to apply SQL and Power BI to a practical financial risk analysis problem. It demonstrated how data can be used to identify patterns, compare default rates across borrower groups and communicate insights that may support lending decisions.
