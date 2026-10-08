# Finology Student Loans

A Claude plugin for financial advisors who work with client federal student debt. Three skills
over one MCP connector to Finology Software's federal loan engine, on the repayment rules
in effect since July 1, 2026: the Repayment Assistance Plan (RAP), the tiered Standard plan, IBR
and ICR, with SAVE abolished and PAYE closed.

## What it does

| Skill | Tool it uses | Question it answers |
|---|---|---|
| student-loan-repayment-review | compare_federal_student_loan_repayment_plans | Which plan can this client elect, and what does each cost over its life? |
| rap-eligibility-and-payment | estimate_rap_monthly_payment | What will RAP cost this borrower each month? |
| filing-status-and-student-loans | compare_married_filing_jointly_vs_separately_student_loans | Does filing separately change the payment, and what does that leave out? |

Every number comes from an engine that is parity-verified against a reference oracle on every
release and stamped with the rule version and date in effect. Nothing in this plugin computes
anything itself; there is no math in the package.

## Install

Claude Code:

```
/plugin marketplace add Finology-tech/finology-student-loans
/plugin install finology-student-loans
```

Cowork: add the plugin from this repository, or connect `https://mcp.finology.tech/free` as a
custom connector and sign in with a free Finology Software login when prompted.

## The connector

`https://mcp.finology.tech/free`, streamable HTTP, OAuth sign-in with a free Finology Software login
(5 calculator questions in total; advisors on a paid plan also get their own clients), read-only. Documentation:
https://finology.tech/agents/. A keyed tier with recorded, verifiable answers is available from the
same page.

## Privacy Policy

Finology Software's privacy policy: https://finology.tech/privacy-policy/

- **Data collection:** the connector receives the figures a tool call carries (loan balance,
  interest rate, income, filing status, household size, loan type) and nothing else.
- **Usage and storage:** figures are used to compute the answer and are not stored. The only
  record is a per-day count of calls by client type, with no inputs, IP address or user agent.
- **Third-party sharing:** none.
- **Retention:** nothing to retain on the free rung.
- **Contact:** support@finology.tech

## Support

Email support@finology.tech. Support is in writing, usually the same day.

## License

MIT. See LICENSE.
