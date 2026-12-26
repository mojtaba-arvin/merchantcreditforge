# Data readiness and evidence gaps

## Current readiness

<badge-placeholder>

**Data-dependent credit underwriting: NO-GO.** The current research supports only a conditional discovery path for merchant-authorized cash-flow visibility, settlement reconciliation, deterministic working-capital calculations, and transparent scenario analysis.

No representative merchant repayment cohort, named lender data partner, approved credit policy, or jurisdiction-specific legal authorization is established. Public benchmarks do not substitute for these missing inputs.

## Data dependencies

| Capability | Required evidence | Current gap | Defensible interim treatment |
|---|---|---|---|
| Sales and settlement aggregation | Merchant-authorized transaction and settlement records with amount, currency, timestamps, channel, refunds, fees, and settlement dates | No partner export or authorized sample established | Use synthetic fixtures or a merchant-provided statement only after permission |
| Working-capital gap | Cash inflows/outflows, supplier due dates, purchases, inventory timing, settlement lag, and existing obligations | No reconciled merchant cash-position sample established | Deterministic calculations with explicit assumptions and missing-data warnings |
| Repayment capacity | Loan offers, approved terms, repayment schedules, arrears, restructures, collections, and mature outcomes | No partner-labelled merchant repayment cohort | Do not produce predictive credit limits or repayment-capacity scores |
| Risk scoring | Verified merchant identity, authorized financial evidence, mature default/arrears labels, and representative cohorts | No target-market ground truth or validated model | No automated scoring; transparent rules may be explored only as lender-approved scenarios |
| Sales-linked repayment | High-frequency net settlements and actual repayment collection records | No reconciled partner feed | Illustrative scenarios only; no recommendation or collection action |
| Identity and fraud controls | Verified account ownership, business identity, beneficial-owner checks, and confirmed fraud outcomes | No authorized verification provider or outcomes established | Manual partner verification; do not infer identity or fraud from proxy signals |

## Public-data limitations

- **World Bank Enterprise Surveys** can provide contextual evidence about firm finance and business conditions. They are survey data, not daily merchant transaction records or loan repayment histories. Coverage, access conditions, and intended-use terms vary by country and dataset.
- **UCI Default of Credit Card Clients** is a consumer credit-card benchmark from a different population and market. It is not a merchant cash-flow or merchant-loan repayment cohort.
- No public benchmark identified in the research provides a validated substitute for authorized merchant transaction data linked to actual lender offers and mature repayment outcomes.
- Public datasets may support limited schema, pipeline, or methodology tests only where their exact terms permit. They must not be used to claim merchant underwriting validity.

## Minimum partner evidence

A credible data-dependent underwriting evaluation would require a qualified lender, PSP, or marketplace partner and a documented agreement covering:
- Merchant authority and consent or other lawful basis for each source.
- Purpose, allowed fields, access, retention, deletion, and permitted derived use.
- Verified merchant and account ownership.
- Transaction, settlement, invoice, inventory, and existing-obligation records.
- Loan offers, terms, repayment schedules, arrears, restructures, collections, recoveries, and mature outcomes.
- Data dictionary, event semantics, timestamps, currency, corrections, missingness, and source lineage.
- The partner's approved credit policy and human review process.

## Conditional interim scope

Subject to lawful merchant authorization, the most defensible early capability is:
- Transaction and settlement visibility.
- Gross-to-net reconciliation and exception reporting.
- Supplier and inventory-related cash timing.
- Deterministic cash-gap and affordability scenarios with explicit assumptions.
- Reviewable workpapers for a financing provider.

This does not authorize access to real merchant data now. Synthetic tests validate software behavior only; they do not prove data rights, model performance, repayment capacity, or fair lending.

## Gates before any underwriting claim

1. A named and qualified lender or financing partner.
2. Written data-use authority, merchant consent where required, and source-specific contracts.
3. Representative merchant transactions and mature repayment outcomes.
4. Lender-approved eligibility, affordability, repayment, exception, and adverse-action policy.
5. Jurisdiction-specific legal, privacy, consumer-protection, and regulatory review.
6. Chronological/out-of-time validation with merchant/business-group holdouts and a label-maturity gap.
7. Calibration, loss, false-decline/appeal, missingness, segment stability, and drift evidence.
8. Independent model-risk, fairness, security, and operational review.

Until these gates pass, do not claim a validated credit score, probability of default, safe credit limit, repayment improvement, or automated underwriting capability.
