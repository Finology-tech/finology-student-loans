---
name: student-loan-repayment-review
description: Review a client's federal student loans and compare every repayment plan they can still elect, on the rules in effect since July 1, 2026 (RAP, tiered Standard, IBR, ICR; SAVE abolished, PAYE closed). Use when an advisor asks which plan a client should choose, what a plan costs over its life, when forgiveness lands, or what a Parent PLUS borrower can do.
tags: [student-loans, repayment, RAP, IBR, PSLF, financial-advisors]
---

# Student loan repayment review

Use the `compare_federal_student_loan_repayment_plans` tool from the Finology Student Loans
connector. It returns, for every plan the loan can elect, the monthly payment, lifetime cost,
forgiveness timing and the estimated tax on any forgiven balance, plus the plans the loan cannot
elect and the rule that excludes each one.

## Gather these before calling

- **balance**: current federal loan balance in dollars.
- **ratePct**: weighted average interest rate as a percentage (6.54 for 6.54%).
- **borrowerAgi**: the borrower's annual adjusted gross income.
- **loanType**: one of `direct_unsubsidized`, `direct_subsidized`, `grad_plus_legacy`,
  `parent_plus`, `direct_consolidation`, `direct_consolidation_with_plus`. The loan type decides
  eligibility, not just the rate, so ask rather than assume. A borrower who does not know can find
  it on studentaid.gov under "My Aid".
- Optional: **filingStatus** (`single`, `mfj`, `mfs`, `hoh`), **spouseAgi** (only when `mfj`),
  **dependents** (a spouse is not a dependent).

If a required value is missing, ask for it. Do not estimate a balance, a rate or an income; the
tool refuses missing inputs by design, and a guessed input produces a confident wrong number.

## Reading the answer

1. Report the lowest monthly payment and the lowest lifetime cost separately. They are often
   different plans, and the difference is the decision the advisor is being paid to make.
2. Report the plans that are excluded and why. An excluded plan is an eligibility rule, not an
   oversight.
3. If the response contains "THE SECOND NUMBER", present both sides of it. It appears for Parent
   PLUS debt, where every income-driven plan is closed as the loans stand but consolidation opens
   ICR. Quote the as-is cost and the consolidated cost together, and state the one-way nature of
   consolidation before calling it a win.
4. Forgiveness figures come with an estimated tax at today's brackets. Say so.
5. Every answer carries `asOf`: the date of the rules used. Quote it.

## What this skill does not do

It does not decide for the client. Retirement timing, cash-flow needs and PSLF intent are facts the
tool does not hold. Present the numbers, name the trade-offs, and leave the recommendation to the
advisor. Figures are for education and planning, not a guarantee of servicer behaviour.
