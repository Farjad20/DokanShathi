# DokanShathi (দোকানসাথী)

**মুখে হিসাব, বুদ্ধিতে ব্যবসা।**

**Team:** Hood Research Department | **Competition:** Aethermind 2026 | **Category:** Daily Goods (FMCG) & Retail

[Live static prototype](https://dynamic-otter-b0bf6a.netlify.app/) · [Pitch video](https://youtu.be/NMg1M71Efrk) · [Repository](https://github.com/Farjad20/DokanShathi)

## Current status — Round 1

This is a bilingual, responsive, interactive static HTML/CSS/JavaScript mockup, not a working accounting system. All transactions, voice conversations, forecasts, recommendations, subscription switches and reminders are prepared demonstrations with illustrative data. No functional backend, database/schema, external API integration, AI/ML implementation, real microphone capture, SMS delivery, payments, authentication or persistent business records is included. No real business or customer data should be entered.

## Problem and proposed solution

Neighbourhood grocery retailers often rely on handwritten records and experience-based stock purchasing. DokanShathi proposes natural Bangla voice entry with clarification and owner confirmation, structured retail records, SKU-level demand forecasting and cash-constrained purchasing recommendations. AI interprets language; deterministic application logic will calculate stock, cash, margins and buying plans. Smart Buy remains advisory; the shop owner decides what to order.

Exploratory team interviews with approximately 10 grocery shopkeepers in December 2026 identified recurring stockouts, manual bookkeeping and self-reported expiry losses. This small qualitative sample is not nationally representative, and willingness to pay is not established.

## Explore the demo

Open `index.html` locally in a modern browser or visit the live prototype. No installation or API key is needed. Use EN / বাংলা to switch languages. Expand the service grid, open Voice and select a scripted transaction. Review and confirm the sample record, inspect Inventory and Smart Buy, then explore Subscription from the account menu. Reset the demo or refresh before independent scenarios. The default Pro preview is for demonstration; no subscription is activated.

## Proposed subscription plans

| Feature | Shathi Free | Shathi Pro |
|---|---|---|
| Price | BDT 0 forever | BDT 399/month |
| Manual sales, purchases and multi-item entry | Included | Included |
| Baki Khata, credit and repayments | Included | Included |
| Inventory, SKU, batch and basic expiry alerts | Included | Included |
| Suppliers, dues, expenses, losses and returns | Included | Included |
| Money & Accounts, cashbook and daily closing | Included | Included |
| Unmet demand, basic profit and sales analytics | Included | Included |
| History, correction and undo | Included | Included |
| Two-way Bangla conversational AI | Limited | Extended |
| Demand Forecast, Stock Balance, Smart Buy | Trial preview | Included |
| Predictive Expiry Forecast, Cash Forecast | — | Included |
| Product Opportunities, advanced analytics, Advice History | — | Included |
| Automated consent-based Baki reminders | — | 40 billable SMS segments/month |
| Advertising | Future sponsored offers | Ad-free |

### Proposed AI allowances

| Allowance | Enhanced trial (up to 30 days) | Free thereafter/month | Pro/month |
|---|---:|---:|---:|
| Billable transcription minutes | 300 | 30 | 450 |
| AI model calls | 600 | 60 | 900 |
| Cloud speech characters | 20,000 | 3,000 | 30,000 |

One trial per verified shop; no automatic billing. Manual management and historical records remain available after trial or allowance exhaustion. These are pilot-testing targets, not enforced entitlements in this static prototype. Optional paid AI/SMS top-ups are proposed. SMS reminders require consent, stop after full repayment or opt-out, and depend on available segments.

## Proposed business model

Hybrid freemium B2B SaaS + retail commerce. Primary revenue: Pro subscriptions. Future revenue: AI/SMS top-ups, clearly labelled sponsored FMCG/wholesale offers, and commissions on fulfilled distributor orders. Sponsors cannot influence independent Smart Buy rankings.

Planning budgets: BDT 20 per established Free shop/month, BDT 160 per Pro shop/month, BDT 220 per trial acquisition. Pro contribution: BDT 239 (59.9%) before shared overhead. At 2,000 established shops, 100 additional monthly trials and BDT 40,000 fixed expenses, projected operating surplus is BDT 1,600 at 20% paid adoption or BDT 27,500 at 25%. These are conditional scenarios, excluding advertising, top-ups, procurement income, taxes and full founder salaries; no achieved revenue or profitability is claimed. Pilot target: 30–50 shops, followed by measured conversion, retention, acquisition cost and service-cost validation.

## Proposed Round 3 architecture (not implemented)

Responsive web frontend; Bangla STT/TTS; structured language-model extraction; FastAPI and PostgreSQL; deterministic transaction validation, statistical forecasting and constrained purchasing optimization; consent-based SMS. Candidate services include Groq Whisper, Google Gemini, Google Cloud TTS, Supabase/PostgreSQL, local SMS gateway and SSLCOMMERZ for future billing. Browser speech services may be evaluated. Provider selection depends on Bangla accuracy, cost, privacy and reliability. These are proposed tools and pricing references, not active integrations.

## SDG alignment

- SDG 8, Target 8.3: support micro-enterprise productivity through better records and purchasing decisions.
- SDG 12, Target 12.3: reduce retail food waste through stock planning and expiry-risk guidance.

Pilot targets: 30% less recording time, 20% fewer stockouts, 5% relative gross-margin improvement, 10% less volume-adjusted inventory working capital and 20% lower expiry losses. These are aspirational product-level proxies, not achieved outcomes or official UN indicators.

## AI and third-party tool declaration — Rulebook Section 7.2

| Tool / material | Actual use in Round 1 |
|---|---|
| OpenAI ChatGPT | AI-assisted ideation, UI design, HTML/CSS/JavaScript generation and revision, sample conversations/data, documentation and business-model drafting |
| Figma and Figma AI/design tools; Copy to Figma | Earlier UI design and prototyping workflow, as declared in the previous README |
| Chromium and Playwright | Local browser/UI checks on earlier prototype revisions |
| Canva | Pitch deck design and layout |
| GitHub | Public source repository and documentation |
| Netlify | Static prototype hosting |
| AI-generated sample data | Fictional shop, scripted dialogues, transactions and illustrative forecasts; not measured outcomes |
| AI-generated pitch media | Fictional shopkeeper imagery and AI-generated video/audio where used; exact generation/audio tools must be confirmed by the team and added below before submission |

**Additional media/AI tools used by team (complete before submission):** record the exact tool names and purposes for any generated images, video, narration, audio, data, coding assistance, stock assets or third-party libraries not listed above. All fully AI-generated images or videos must carry clear visible labels/watermarks. Do not claim tools were used if they were not. The final local HTML inspection found no external script sources or HTTP(S) URLs; no external runtime AI/API integration is declared for Round 1. Earlier UI testing is not a certification of this latest revision.

Proposed future providers listed above are not represented as currently integrated. Update this declaration with actual APIs, libraries, models and licenses during the permitted build phase. Team members remain responsible for reviewing generated materials, verifying facts and respecting third-party licenses.

## Competition compliance

Aethermind 2026 rulebook Sections 3.2, 5.2, 5.3, 7.1 and 7.2: public repository created on or after 25 November 2026; only static frontend and documentation before 11 December 2026 at 12:00 PM Bangladesh time. If qualified and confirmed, functional development occurs 11 December noon–20 December 11:59 PM. Commit on at least 8 of the 10 build days; each registered coding contributor uses their own GitHub account. Demo Day code freeze: 21 December at 2:00 PM. No pre-written functional code or bulk upload of pre-built implementation.

## License

See the repository's `LICENSE` file (existing MIT license). Preserve the license and copyright notice; verify rights to all third-party materials before publication.
