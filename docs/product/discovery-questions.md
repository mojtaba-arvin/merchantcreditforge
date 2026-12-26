# Product discovery questions

These questions identify evidence needed to validate MerchantCreditForge. They intentionally do not prescribe an API, schema, package, service, lender integration, architecture, model, or implementation.

## Buyer, user, and workflow

1. Which qualified lender, PSP, marketplace, or financing provider has the concrete problem?
2. Who is the economic buyer, daily user, accountable product owner, and credit-risk sponsor?
3. Which merchant segment, business type, geography, and working-capital product are in scope first?
4. What exact decision or workpaper should the product support?
5. What existing lender, ERP, PSP, marketplace, or underwriting systems are already used?
6. What evidence would show that an independent product is needed rather than an extension of an existing provider system?

## Merchant cash flow and financial semantics

7. Which transaction, settlement, invoice, bank, inventory, supplier, and obligation sources can be lawfully accessed?
8. How should gross sales, refunds, fees, taxes, net settlements, bank receipts, revenue, margin, and free cash be distinguished?
9. What time windows and seasonality patterns matter to the first merchant segment?
10. How should settlement lag, missing days, late events, reversals, chargebacks, and currency conversion be handled?
11. Which supplier due dates, inventory purchases, existing loans, and operating expenses are needed to understand the cash gap?
12. What minimum reconciliation evidence is required before a scenario is shown as complete?

## Data rights, identity, and privacy

13. Who owns each source account and who can authorize access on behalf of the merchant?
14. What notice, consent, lawful basis, partner contract, and permitted-purpose terms apply to each source?
15. Which lender and merchant identifiers must be tokenized or minimized?
16. What retention, deletion, revocation, correction, audit, backup, and incident-response obligations apply?
17. How will tenant and lender boundaries prevent one provider from seeing another provider's merchant data?
18. Which jurisdiction-specific data residency, outsourcing, credit-report, and consumer/SME protection rules apply?

## Credit policy and human authority

19. Which decisions remain exclusively with the lender and its authorized underwriters?
20. What eligibility, affordability, buffer, tenor, pricing, exception, and escalation rules are approved by the lender?
21. What disclosures, reason codes, adverse-action explanations, dispute, correction, and appeal processes are required?
22. Under what evidence and approvals, if any, could predictive scores or credit-limit suggestions be considered?
23. What is the required human review and override record for every consequential recommendation?

## Repayment outcomes and model validation

24. Which loan offers, accepted terms, disbursements, repayment schedules, arrears, restructures, collections, recoveries, and defaults can the partner lawfully provide?
25. What observation horizon makes an outcome mature, and how are censored or restructured loans labelled?
26. What chronological and merchant-held-out evaluation design prevents future-data and related-account leakage?
27. Which calibration, loss, false-decline, appeal, missingness, segment-stability, and drift measures are required?
28. What independent model-risk, fairness, and legal review is needed before assisted decisioning?

## Commercial and adoption evidence

29. Which commercial model—API pricing, SaaS licensing, revenue share, or another arrangement—has evidence of buyer willingness to pay?
30. What support, audit, service, and integration expectations would a real partner require?
31. Which open-source references or existing systems are actually suitable after license, security, and production-readiness review?
32. What evidence would justify changing the current deferred status or authorizing a focused pilot?

## Evidence required before stronger claims

Before documenting measured outcomes or underwriting capability, obtain:
- A named accountable owner and qualified partner.
- Written data authority and source-specific merchant consent where required.
- Representative, reconciled merchant transaction data and mature repayment outcomes.
- Lender-approved policy and human-review procedures.
- Jurisdiction-specific legal and compliance approval.
- Repeatable, independent evaluation and fairness evidence.
- Security, privacy, retention, and tenant-isolation acceptance.
