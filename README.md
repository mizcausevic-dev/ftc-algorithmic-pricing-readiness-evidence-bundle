# ftc-algorithmic-pricing-readiness-evidence-bundle

> **FTC Algorithmic Pricing Readiness Evidence Bundle v0.1 draft.** A Kinetic Gain Protocol Suite Evidence Bundle profile for retailers / marketplaces / brands using AI in personalized pricing, dynamic pricing, surge pricing, recommendation ranking, and ad personalization. Aligned in vocabulary with FTC Section 5 + FTC's 2023 algorithmic-pricing enforcement signaling + FTC Operation AI Comply (2024) + EU Omnibus Directive 2019/2161 Article 6a + state pricing-transparency laws (NY S365A, CA SB-892).

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com) RetailTech 6-pack.

> Status: v0.1 draft. Canonical example bundle at [`examples/parkway-marketplace-2026q4-bundle.json`](./examples/parkway-marketplace-2026q4-bundle.json).

## Why this exists

FTC Section 5 prohibits unfair or deceptive acts or practices. The FTC's 2023 enforcement signaling on algorithmic pricing (Amazon Prime case, Operation AI Comply 2024) makes clear that material non-disclosure of price personalization is potentially deceptive, and that algorithmic pricing decisions that disparate-impact protected classes can be unfair. EU Omnibus Directive 2019/2161 Art 6a mandates disclosure of personalized pricing to EU consumers. State laws (NY S365A ATBP, CA SB-892, CO ADM rules) layer additional transparency + bias-audit obligations.

A retailer operating across these regimes needs to organize evidence in one place. This bundle provides the scaffolding.

## The 12 evidence sections

| # | Section | What goes here |
|---|---|---|
| 1 | **AI system inventory** | List of every AI tool that touches pricing, ranking, loyalty, fraud, ad targeting. Owner. Last reviewed. |
| 2 | **Personalized pricing disclosure artifacts** | The actual disclosure modal / banner / footer the consumer sees. URL + content hash + screenshot. |
| 3 | **Annual algorithmic bias audit reports** | Results of disparate-impact testing for pricing / ranking / loyalty by protected class (ZIP-proxied income, language, device class). |
| 4 | **Vendor AI due-diligence dossiers** | One per third-party AI vendor (pricing engine, recommender, fraud model, ad-tech). |
| 5 | **Automated decisionmaking opt-out evidence** | How consumers opt out of ADM, telemetry showing opt-outs honored end-to-end. |
| 6 | **Right-to-explanation logs** | Sample explanations produced for consumers who exercised their right. |
| 7 | **Consumer notice exemplars** | Pre-use notices required by CCPA / CPRA / CPPA ADMT regs + state analogs. |
| 8 | **Biometric consent + retention records** | Per BIPA §15(b)+(c) requirements. Consent collection method, retention envelopes. |
| 9 | **Dark patterns review** | Documentation that pricing displays, opt-outs, and cancellation flows do not employ dark patterns. |
| 10 | **Incident response log** | Pricing-discrimination complaints, recommendation-bias surface complaints, refund-discrimination claims. |
| 11 | **Training data provenance** | Where training data came from. Whether it includes scraped / protected / minor-targeting data. |
| 12 | **External audit results** | If applicable: SOC 2, third-party algorithmic audit, EU AI Act conformity assessment. |

Each section: artifact present (boolean), owner, last reviewed (date), storage location.

## Compliance posture

RetailTech-readiness scaffolding for FTC Section 5 + FTC 2023 algorithmic pricing guidance + Operation AI Comply + EU Omnibus Directive Art 6a + state retail AI laws. The bundle organizes evidence but does not by itself establish compliance with any framework. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "FTC-compliant" without an external attestation.

## Composes with

| Repo | Role |
| --- | --- |
| [`retail-decision-record-audit-stream`](https://github.com/mizcausevic-dev/retail-decision-record-audit-stream) | Sibling audit-stream Operator (event spine that feeds this bundle) |
| [`state-retail-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-retail-ai-disclosure-tracker) | Sibling state-tracker (the per-state obligations this bundle organizes evidence for) |
| [`consumer-pricing-bias-coverage-lab`](https://github.com/mizcausevic-dev/consumer-pricing-bias-coverage-lab) | Sibling bias-coverage lab (produces evidence section #3) |
| [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) | Underlying Evidence Bundle conventions |

## License

MIT — see [`LICENSE`](./LICENSE).
