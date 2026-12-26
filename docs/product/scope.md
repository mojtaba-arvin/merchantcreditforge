# Product scope and decision boundaries

## Product boundary

MerchantCreditForge is a proposed merchant cash-flow and working-capital decision-support capability for qualified financing providers. It is not itself a lender or a substitute for a lender's authoritative loan-origination, servicing, credit-policy, or approval systems.

## Candidate capabilities

The following are discovery-level capabilities, not a commitment to implement them:

- **Evidence consolidation:** organize authorized transaction, payment, invoice, settlement, account, inventory, and repayment records.
- **Financial reconciliation:** distinguish transaction volume, gross sales, net settlement, bank receipts, refunds, fees, taxes, reversals, and chargebacks.
- **Cash-flow visibility:** present time-bounded inflows, outflows, settlement delays, supplier due dates, existing obligations, and inventory-cycle timing.
- **Working-capital analysis:** estimate a cash gap from documented assumptions and show missing or incomplete inputs.
- **Scenario exploration:** compare illustrative affordability and repayment schedules under explicit sales, timing, refund, and obligation assumptions.
- **Evidence-linked explanations:** make source records, calculations, policy versions, assumptions, and uncertainty reviewable.
- **Underwriter workpapers:** support a qualified lender's human review without taking the decision away from that lender.

## Conditional and deferred capabilities

These capabilities require evidence and approvals not currently established:

- Predictive credit-risk or probability-of-default models.
- Credit-limit recommendations based on merchant repayment outcomes.
- Revenue-linked repayment recommendations based on reconciled net settlements.
- Credit-bureau or regulated financial-data integrations.
- Automated eligibility, approval, decline, pricing, limit changes, collections, or adverse actions.
- Cross-provider or pooled merchant-data views.

They remain out of scope until the relevant partner, lawful data access, merchant authority/consent, mature outcome labels, lender policy, jurisdictional review, and independent validation are in place.

## Explicit exclusions

- Acting as the lender, funder, payment processor, credit bureau, or collections agency.
- Making autonomous credit approvals, denials, pricing, limit changes, or collection decisions.
- Treating gross sales or marketplace volume as cash available for repayment.
- Treating consumer credit labels or broad SME survey responses as merchant repayment ground truth.
- Scraping social media, contact graphs, or non-consented alternative data as default underwriting inputs.
- Reusing one lender's merchant financial data for another lender or unrelated marketing without separate lawful authority.
- Claiming that a score, scenario, or recommendation guarantees repayment or removes lender risk.

## Decision authority

The qualified lender owns and approves:
- Product eligibility and underwriting policy.
- Credit amount, tenor, repayment frequency, and affordability buffers.
- Pricing, fees, disclosures, collateral, and guarantees where applicable.
- Approval, decline, refer, and exception thresholds.
- Adverse-action explanations, appeals, and escalation authority.
- The use of any model, score, or external credit report in a consequential decision.

MerchantCreditForge may organize evidence and calculate transparent scenarios. It does not enact the lender's decision. Missing, stale, unauthorized, contradictory, or insufficient data must result in an incomplete or referred state rather than a fabricated or overconfident score.

## Financial semantics

Any future evaluation must keep these concepts distinct:
- Gross transaction amount and gross sales.
- Refunds, reversals, chargebacks, fees, taxes, and other deductions.
- Net settlement amount and settlement date.
- Bank cash received and accounting revenue.
- Cost of goods, gross margin, supplier obligations, operating expenses, taxes, and existing debt.
- Cash available for repayment and the timing of future obligations.

Sales volume alone is not repayment capacity. Revenue-linked repayment scenarios require reliable net settlement evidence, refund and chargeback treatment, caps, and explicit merchant understanding and consent.

## Privacy, security, fairness, and compliance

Financial transaction, account, and beneficial-owner information is sensitive. Any future use requires:
- Verified authority to access each merchant account and source.
- Purpose limitation, data minimization, clear notice, and source-specific consent or other lawful authority.
- Defined controller/processor responsibilities and contractual data-use rights.
- Tenant and lender isolation, least privilege, encryption, key management, and auditable access.
- Retention, correction, deletion, revocation, backup, and incident-response rules.
- Fairness and proxy-risk review across relevant merchant segments.
- Jurisdiction-specific credit, privacy, consumer/SME protection, outsourcing, data-residency, and model-risk review by qualified legal and compliance owners.
- Human underwriter authority and a merchant correction, dispute, or appeal path.

These are requirements to resolve, not evidence that controls or approvals already exist.
