---
name: rap-eligibility-and-payment
description: Estimate a borrower's monthly payment under the Repayment Assistance Plan (RAP) from income, filing status and household size, on the current federal rules. Use when an advisor or borrower asks what RAP will cost, how the $50 dependent deduction works, or how RAP differs from the plans it replaced.
tags: [RAP, student-loans, income-driven, financial-advisors]
---

# RAP eligibility and payment

Use the `estimate_rap_monthly_payment` tool from the Finology Student Loans connector.

## Inputs

- **annualIncome** (required): the borrower's adjusted gross income for the year.
- **filingStatus**: `Single`, `MarriedFilingJointly`, `MarriedFilingSeparately`, `HeadOfHousehold`.
- **spouseAnnualIncome**: counted only when filing jointly.
- **familySize**: the borrower, plus the spouse when filing jointly, plus dependents. `1` is the
  borrower alone; a joint filer with two children is `4`. The tool derives qualifying dependents
  from this and echoes the count back; a spouse is never a dependent.

## How RAP works, so the number makes sense

RAP is assessed on full adjusted gross income with no poverty-line shield, on a sliding scale from
1% to 10% of income by bracket, less $50 a month per qualifying dependent, with a $10 minimum
payment. The tool states this in every answer; repeat it when the payment surprises someone.

## Limits

This is the RAP payment only. It is not a comparison against IBR, ICR or the tiered Standard
plan, and it does not project forgiveness. For those, use the repayment review skill and its
comparison tool. Some loan types cannot enter RAP at all (Parent PLUS as it stands, for example);
the comparison tool reports that, this one does not.
