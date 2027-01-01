# Product content evidence

Original product review on 6 October 2026. UP³ product evidence is pinned to `EscoCodesETH/UP3` commit `69e042210be7f16a62c5ab3fbcb24690fc176f79`. This was a bounded read of product code and assertions for the website; no UP³ implementation was dispatched and no product tests were run.

## Verified claim basis

| Website claim | Evidence inspected |
| --- | --- |
| UP³ covers pay, personnel, reconciliation and travel; STARS is the travel product name | Product `README.md`, current implemented-code and claim-scope descriptions |
| Deterministic eligibility evaluation with unresolved facts, attestations and citations | `engine/src/modules/evaluation/determinations.ts`; `web/src/shared/ui/components.tsx` verdict metadata and source-excerpt UI |
| Recorded amounts can carry rate/source metadata; placeholder and uncorroborated amounts remain marked | `web/src/shared/ui/components.tsx`; `web/src/features/travel/components/DraftBreakdown.tsx` |
| Member record correction requests require office review; a request alone does not change a fact | `engine/test/record-review-routes.test.ts`, lines 78–100; personnel work-board source |
| Reconciliation produces candidate findings; human disposition is separate | `engine/src/modules/reconciliation/resolution.service.ts`, lines 614–624 |
| Member travel shows actions, authorizations, vouchers, documents and history | `web/src/features/travel/MyTravel.tsx`, current page contract and imports |
| Issued orders, authorization review and later voucher filing are distinct | `web/src/features/travel/MyTravel.tsx`, lines 1–18; travel source-basis contracts |
| Travel allowance explanations distinguish trip totals, rates, supplied inputs and waiting items | `web/src/features/travel/components/DraftBreakdown.tsx`, lines 49–134 |
| An allowance determination and voucher comparison are not payment | `DraftBreakdown.tsx` explicit payment boundary; `scripts/run-member-demo.mjs` demo boundary descriptions |
| Illustrative housing citations are real retained references | `spec/data/shared/entitlements/bah.json`, authority entries for 37 U.S.C. §403 and FMR-7A Chapter 26, lines 22857–22860 |

The synthetic housing example illustrates an unresolved-fact path. It is not a freshly calculated engine result, and its depiction does not assert entitlement eligibility or a payable amount. The separate pay statement and finance record below the walkthrough show an eligible housing entry in a different synthetic case.

## Visual and demo provenance

The 22 October 2026 UP³ outreach package documents these captures of the development demo at commit `78d39a06`. All names, identifiers, amounts and orders in the captures are synthetic. The site uses WebP versions at the original 2880 × 1800 resolution. No product content was redrawn. The screenshots show that build and do not establish live government use.

| Website asset | Outreach capture | What the screen shows |
| --- | --- | --- |
| `finance-queue.webp` | `fm-work.png` | Finance assignments and which cases await member or technician action |
| `member-les.webp` | `member-les.png` | Member LES with pay line explanations and $1,872 in housing allowance |
| `finance-pay-record.webp` | `fm-record-pcs.png` | Same member and amount, eligibility and citation to 37 U.S.C. § 403(a) |
| `stars-travel.webp` | `member-travel.png` | Issued order, pending member action and voucher history |
| `stars-order.webp` | `member-order.png` | PCS travel days, leave information and report date |

The member leave screen in the same package (`member-leave.png`) shows a leave balance and request workflow. The TrueNumbers LLC capability statement and UP³ Capability Read-Ahead identify James Escobar as the founder, a former Air Force Financial Management NCO with nearly a decade in financial management and a software engineering background.

No public demo URL was supplied or verified. A local-only product launcher is not a visitor-facing demo link. Demo buttons therefore use the requested mailto fallback.

## Government acquisition pathways

The Department of the Air Force, Business and Enterprise Systems Directorate, notified TrueNumbers LLC on 23 December 2026 that the UP³ white paper was Selectable for entry into the BES Marketplace. The AFLCMC/GB memorandum identifies Commercial Solutions Opening FA8771-26-S-C001, Call 0001 and control number 11260111. Its five focus areas are 3.1 Software Development, 3.2 Super Intelligence & Machine Learning (SI/ML), 3.7 Emerging Technology & Research and Development Prototyping, 3.12 Data Management and 3.15 Compliance.

TrueNumbers LLC supplied the SBA-certified SDVOSB designation. It applies to the business. The Marketplace designation applies to the UP³ white paper and does not constitute a contract award. The signed memorandum is not a public site asset.

## Claim boundaries

The product README describes local synthetic development, without production deployment, external-system integration, authority to pay/post or an accredited security posture. The site presents the products as in development and invites a demonstration. It omits operational pilots, government endorsements, partner logos, AI and blockchain claims. No future integration or planned deployment is described as implemented.

UP³ is described by its supplied function: Air Force pay, personnel and travel. Product documents use inconsistent long-form expansions of the brand, so this site does not select one. STARS is treated as the named travel service; no unverified acronym expansion is invented. LES, BAH, PCS, TDY and JTR are explained when introduced.
