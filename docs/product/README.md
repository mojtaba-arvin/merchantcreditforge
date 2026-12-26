# MerchantCreditForge product documentation

This directory records the merchant-financing decision-support concept, its product boundaries, data readiness, research references, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Product overview](overview.md) — merchant cash-flow problem, intended users, concept, and candidate workflow.
- [Product scope and decision boundaries](scope.md) — capabilities, exclusions, lender authority, financial semantics, and risk controls.
- [Data readiness and evidence gaps](data-readiness.md) — data dependencies, public-data limitations, partner requirements, and conditional MVP boundary.
- [Research and reusable references](research-landscape.md) — dataset and open-source research, with limitations and adoption caveats.
- [Competitive landscape](competitive-landscape.md) — directional comparison with Stripe Capital, YouLend, and Parafin.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence needed before product, data, and governance commitments.

## Current status

MerchantCreditForge remains an exploratory, deferred product candidate. The existence of this repository and these documents does not approve implementation, launch, real merchant-data processing, lending, or underwriting. The initial defensible discovery boundary is merchant-authorized cash-flow visibility and transparent working-capital scenarios; data-dependent credit decisions remain blocked by missing partner outcomes, authorization, legal review, and lender governance.

No named lender, pilot, merchant cohort, accountable product owner, approved credit policy, validated model, or measured commercial outcome is established.

## Documentation principles

- Treat merchant financial information as sensitive and purpose-limited.
- Preserve source, timestamp, currency, settlement state, assumptions, and uncertainty.
- Distinguish sales, revenue, margin, settlement, cash receipt, and free cash available for repayment.
- Never infer repayment capacity from sales volume alone.
- Keep lender policy and consequential credit decisions under qualified human authority.
- Treat public datasets as contextual or methodological references unless their population, labels, terms, and intended use match the target task.
- Do not imply that consent, data access, partner agreements, legal approval, or production readiness exists.
- Do not publish private planning metadata, internal identifiers, or unrelated project information.
