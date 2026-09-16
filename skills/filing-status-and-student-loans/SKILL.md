---
name: filing-status-and-student-loans
description: Compare filing jointly against filing separately for a married borrower on income-driven student loan plans, and state plainly which half of the decision the numbers leave out. Use when a married client asks whether filing separately will lower their student loan payment.
tags: [student-loans, married-filing-separately, tax, financial-advisors]
---

# Filing status and student loans

Use the `compare_married_filing_jointly_vs_separately_student_loans` tool from the Finology
Student Loans connector. It runs the same federal loan book both ways and reports the swing in the
best income-driven plan's monthly payment and lifetime cost.

## Inputs

- **balance**, **ratePct**, **borrowerAgi**, **spouseAgi** (all required, in dollars and percent).
- **dependents** (a spouse is not a dependent) and **loanType** (see the repayment review skill).

## Presenting the result

The answer is the loan side only, and it says so. Filing separately can lower an income-driven
payment because the spouse's income stops counting, and it can cost the household the student
loan interest deduction, education credits and favourable brackets; in community-property states
the income split is a further calculation. The tool does not model that tax cost, and it is often
large enough to reverse the loan-side answer.

Always present both halves together: the loan-side swing from the tool, and the tax-side question
that needs the household's actual return. Do not present the loan-side number as the decision.
