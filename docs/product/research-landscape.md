# Research landscape and reusable references

## Purpose and limitations

This document summarizes desk research into public datasets and open-source projects adjacent to merchant operations, lending workflows, scorecards, and model monitoring. It is a discovery reference, not a procurement recommendation, architecture decision, or claim that any component is production-ready for MerchantCreditForge.

License, version, security posture, dependencies, maintenance, and permitted commercial use must be rechecked against each project's current first-party files before adoption.

## Dataset and evidence references

| Source | Relevant use | Important limitation |
|---|---|---|
| World Bank Enterprise Surveys | Context about access to finance, firm characteristics, and business conditions | Periodic survey responses are not merchant transaction streams or loan repayment labels; access and terms vary by dataset |
| UCI Default of Credit Card Clients | Methodology and data-pipeline exercises for consumer credit classification | Consumer credit-card population; not merchant financing, cash-flow, or merchant-loan ground truth |
| Partner merchant transactions and repayment outcomes | The only credible route to target-specific underwriting evidence | Requires a qualified partner, merchant authority/consent, contract, mature outcomes, and jurisdictional approval |

No raw public dataset was acquired in the reviewed research. No merchant bank statement, POS/PSP transaction, credit report, borrower identity, or repayment record was accessed. The research does not establish an available partner dataset or lawful production data feed.

## Open-source projects inspected

| Project | Relevant overlap | Limitations and adoption caution |
|---|---|---|
| [Apache Fineract Loan Origination](https://github.com/apache/fineract-loan-origination) | Loan-application workflow, configurable scoring strategy, multi-stage approval, and loan-system integration patterns | Research described it as a proof of concept, not a production-ready underwriting system; identity, bureau, and partner integrations require separate validation |
| [ERPNext](https://github.com/frappe/erpnext) | Merchant operational records such as invoices, payments, stock, purchasing, sales, and cash-flow reporting | ERP operational data is not a PSP aggregation service or a validated credit-risk model |
| [OptBinning](https://github.com/guillermo-navas-palencia/optbinning) | Interpretable binning and scorecard-related methods | A statistical component cannot create valid merchant labels, calibration, or lender governance |
| [Apache Fineract](https://github.com/apache/fineract) | Loan products, schedules, repayments, collections, accounting, and multi-tenant lending workflows | Lending/servicing capabilities do not supply merchant cash-flow underwriting or partner data rights |
| [Evidently](https://github.com/evidentlyai/evidently) | Data quality, drift, and model/prediction monitoring | Monitoring metrics do not establish calibration, fairness, legal compliance, or model-risk approval |
| [Fairlearn](https://github.com/fairlearn/fairlearn) | Group-metric analysis and fairness assessment methods | Technical metrics do not determine the applicable legal standard or replace governance |
| [scorecardpy](https://github.com/ShichenXie/scorecardpy) | Scorecard methodology reference | A package or methodology does not supply representative merchant outcomes or validate a production model |

These projects are analogues or possible reusable references only. No library, lending core, model, data provider, or deployment approach is selected by this document.

## Research-derived cautions

- A loan-origination proof of concept must not be described as a production lending system.
- Merchant ERP records can help explain operations but do not by themselves prove settled cash or repayment outcomes.
- Consumer credit benchmarks do not establish merchant creditworthiness.
- Scorecard binning, drift monitoring, and fairness metrics are separate technical capabilities; none independently establishes a valid or compliant underwriting model.
- Sales volume is not repayment capacity. Refunds, fees, taxes, cost of goods, supplier obligations, existing debt, settlement timing, and operating expenses matter.
- Any external dependency requires an exact license, permitted-purpose, commercial-use, retention, and model-training review.

## Revalidation

Before adopting any reference, inspect its current repository, release/version, license file, security advisories, maintenance status, dependency tree, and intended-use terms. Recheck dataset access categories and agreements for the exact country, wave, and use case. Revisit this landscape when a named partner, target workflow, or distribution model is established.
