# DokanShathi (দোকানসাথী)

**মুখে হিসাব, বুদ্ধিতে ব্যবসা।**

**Team:** Hood Research Department | **Competition:** Aethermind 2026, BRAC University Computer Club | **Category:** Daily Goods (FMCG) & Retail

[Live static prototype](https://dynamic-otter-b0bf6a.netlify.app/) · [Pitch video](https://youtu.be/J6PtH1RPKUU) · [Pitch deck (Google Drive PDF)](https://drive.google.com/file/d/1zAL6JjlHFMgnuZJadzRVyBBMnQq6HfKF/view?usp=sharing) · [Repository](https://github.com/Farjad20/DokanShathi)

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

One trial per verified shop after onboarding; enhanced access ends after 30 days or exhaustion of the enhanced allowance, with no automatic billing. Manual management and historical records remain available after trial or allowance exhaustion. These are pilot-testing targets, not enforced entitlements in this static prototype. Optional paid AI top-ups are proposed for both plans; SMS top-ups are proposed for Pro only. SMS reminders require consent, stop after full repayment or opt-out, and depend on available segments.

## Proposed business model

Hybrid freemium B2B SaaS + retail commerce. Primary revenue: Pro subscriptions. Future revenue: AI/SMS top-ups, clearly labelled sponsored FMCG/wholesale offers, and commissions on fulfilled distributor orders. Sponsors cannot influence independent Smart Buy rankings.

Planning budgets: BDT 20 per established Free shop/month, BDT 160 per Pro shop/month, BDT 220 per trial acquisition. Pro contribution: BDT 239 (59.9%) before shared overhead. At 2,000 established shops, 100 additional monthly trials and BDT 40,000 fixed expenses, the projected monthly operating result is a deficit of BDT 24,300 at the 15% planning rate, a surplus of BDT 1,600 at 20% paid adoption, or a surplus of BDT 27,500 at 25%. These are conditional scenarios, excluding advertising, top-ups, procurement income, taxes and full founder salaries; no achieved revenue or profitability is claimed. The internal business plan proposes an initial 30–50 shop pilot, subject to team confirmation and pilot feasibility, followed by measured conversion, retention, acquisition cost and service-cost validation.

## Proposed Round 3 architecture (not implemented)

Responsive web frontend; Bangla STT/TTS; structured language-model extraction; FastAPI and PostgreSQL; deterministic transaction validation, statistical forecasting and constrained purchasing optimization; consent-based SMS. Candidate services include Groq Whisper, Google Gemini, Google Cloud TTS, Supabase/PostgreSQL, local SMS gateway and SSLCOMMERZ for future billing. Browser speech services may be evaluated. Provider selection depends on Bangla accuracy, cost, privacy and reliability. These are proposed tools and pricing references, not active integrations. The proposed Round 3 architecture, technology stack, API providers, feature scope and implementation roadmap are subject to change based on technical feasibility, mentor feedback, testing, cost analysis and user requirements during the official development period.

## SDG alignment

- SDG 8, Target 8.3: support micro-enterprise productivity through better records and purchasing decisions.
- SDG 12, Target 12.3: reduce retail food waste through stock planning and expiry-risk guidance.

Pilot targets: 30% less recording time, 20% fewer stockouts, 5% relative gross-margin improvement, 10% less volume-adjusted inventory working capital and 20% lower expiry losses. These are aspirational product-level proxies, not achieved outcomes or official UN indicators.

## AI and third-party tool declaration — Rulebook Section 7.2

The following consolidated disclosure covers the frontend, pitch deck, pitch video and documentation. It combines the team's confirmations and the declarations supplied by the slide and video makers. We will update it as new tools are used.

| Tool / material | Actual use in Round 1 |
|---|---|
| Figma | Frontend UI/UX design and prototyping |
| ChatGPT (OpenAI) | Limited frontend coding assistance; product planning, business-model refinement, script preparation, documentation and fictional image generation |
| Claude (Anthropic) | Static frontend code and simulated sample data assistance (reported by the slide maker); drafting and designing pitch slides, checking business-model calculations, wording and declaration edits; video production code and editing |
| Copy to Figma | Earlier frontend design workflow |
| Chromium and Playwright | Local prototype browser checks and screenshots |
| GitHub | Public source repository and documentation |
| Netlify | Static prototype hosting |
| Google Drive and YouTube | Pitch deck sharing and pitch video publication |
| Microsoft Edge neural TTS via edge-tts | Fictional character voices, not the human narrator |
| AI-assisted sample data | Fictional shop, scripted dialogues, transactions and illustrative forecasts; not measured results |

### Frontend and pitch deck disclosure

The frontend uses plain HTML, CSS and JavaScript; Figma was used for UI/UX design and ChatGPT provided limited coding assistance. The slide maker also reports Claude assistance with static mockup code and simulated sample data. Claude assisted in drafting and designing the slides, checking business-model calculations, wording edits and preparing the declaration. The team supplied the idea, research sources, interview findings and business-model decisions, and reports reviewing the numbers, claims and screens. AI was not used to invent research findings, interviews, quotes, customers or partnerships. Market figures cite their original public sources. The local static mockup uses system font fallbacks (Inter and Noto Sans Bengali where installed), no external library or framework imports, and no live product API integration.

The submitted pitch deck includes a fictional AI-generated shopkeeper image visibly labelled as such. Prototype screenshots show simulated data. Market research is exploratory and financial and impact projections are targets, not achieved outcomes. Fully AI-generated images or videos must be visibly labelled on the media itself, not merely in this README. See the pitch video declaration below for the actual generated imagery and audio and the complete reported production toolchain.

### Planned integrations — not used in the Round 1 product

| Service | Planned purpose | Status |
|---|---|---|
| Google Gemini (structured output) | Extract structured items and quantities from Bangla text or transcribed speech | Planned |
| Browser speech recognition / Groq Whisper | Bangla speech-to-text; provider to be confirmed | Planned |
| Google Cloud TTS | Bangla voice replies; provider to be confirmed | Planned |
| Local SMS gateway | Consent-based Baki reminders; provider to be confirmed | Planned |
| Payment gateway (e.g. SSLCOMMERZ) | Subscription payments; not selected | Planned |
| FastAPI, PostgreSQL (open source) | Backend and database | Planned |

No functional product integration is claimed. AI will interpret language, while application-owned calculations and validation will handle stock, cash, margins, statistical forecasts and budget-constrained buying advice. Missing prices or costs will not be guessed; the owner must confirm transactions before saving. Update this declaration when actual APIs, libraries, models or tools are used during the permitted build period. Third-party media-production tools listed below are separate from the product runtime.

## Pitch video

**Watch:** [DokanShathi pitch video](https://youtu.be/J6PtH1RPKUU) · 2:59 · 1920×1080 · Bangla, with Bangla on-screen subtitles

| Time | Section | What it shows |
|---|---|---|
| 0:00–0:30 | Introduction | Team, product and problem: a grocery shop's stock-outs, overstock, credit (baki) and limited capital, plus our preliminary interview findings |
| 0:30–2:25 | How it works | Bangla voice or text records, demand forecast and Stock Balance. **Smart Buy** gives profitability-aware, budget-constrained purchasing advice: it weighs demand, gross margin, stockout risk and expiry risk, and stays within the shop's safe purchasing budget. Then expiry alerts and the system architecture |
| 2:25–2:45 | SDG impact | SDG targets 8.3 and 12.3, with five pilot indicators measured against a baseline. No results are claimed |
| 2:45–2:59 | Launch & growth | Free pilot, Free and Shathi Pro (৳399/month) plans, and a staged growth plan. All targets are proposed, not achieved |

### AI declaration: pitch video

As required by Section 7.2 of the Aethermind 2026 Official Rulebook, AI-generated images are labelled on screen, and the production tools reported by our video maker are listed below.

| Element | How it was made | Label in the video |
|---|---|---|
| **Narration** | **Naimul Alam Sadman — human narration recorded by our teammate (not AI-generated)** | — |
| **Character voices** (Rohim mama, the DokanShathi assistant, the customer) | AI text-to-speech: Microsoft Edge neural voices `bn-BD-PradeepNeural`, `bn-BD-NabanitaNeural` and `bn-IN-BashkarNeural`, through the open-source `edge-tts` client | Declared here |
| **Story photographs and close-ups**, and the characters (Rohim mama, the customer) | AI image generation (ChatGPT, OpenAI), based on an AI-made reference image. The close-ups are crops of that reference image. The characters are fictional | **AI-নির্মিত ছবি · কাল্পনিক চরিত্র** |
| **Animation, charts, diagrams, subtitles** | Code written with an AI coding assistant (Claude, Anthropic) using Remotion (React/TypeScript) | — |
| **Music, ambience and sound effects** | Original audio synthesised in Python (NumPy/SciPy), with code written with Claude. No stock audio | — |
| **Planning, business model and script** | ChatGPT (OpenAI) helped with product planning, business model refinement, script preparation and production instructions. Claude helped with script editing, narration timing and the edit. The team reviewed and approved the final script | — |

**Prototype demonstration materials**
- **App screens:** these are captures of our own static frontend prototype. They are labelled **প্রোটোটাইপ প্রদর্শনী | নমুনা তথ্য**.
- **Voice conversation:** this is a sample demonstration, labelled **AI ট্রায়ালের নমুনা প্রদর্শনী**.

### Data shown in the video

| Type | Where | What it is |
|---|---|---|
| **Synthetic prototype data** | 0:30–2:25 (sales, stock, demand, Smart Buy budget and plan) | Sample data for one fictional shop, built into our prototype. These are not real shop records or measured results |
| **Exploratory primary research** | 0:14–0:20 (research card) | The team's own approximate figures from a small number of exploratory shopkeeper interviews. They are self-reported and not nationally representative |
| **Hypothetical business projections** | 2:45–2:56 (pilot, shop-count milestones, plans, revenue streams) | Proposed targets, labelled **প্রস্তাবিত পরিকল্পনা · লক্ষ্যমাত্রা, অর্জন নয়**. Nothing has been achieved yet, and future revenue streams are marked as not yet secured |

The video contains no testimonials, revenue, traction, achieved impact or AI performance metrics.

### Production costs and external assets

- **No paid API calls** were made during video production. The character voices came from the free Microsoft Edge voices through `edge-tts`, with no API key.
- **AI assistants:** ChatGPT and Claude were used through the team's own accounts. Any subscription costs are not itemised here.
- **No stock assets:** no stock footage, photos or music was used.
- **No third-party brand artwork:** the SDG tiles are our own designs in the official SDG colours, and the Bangladesh map is a simplified outline drawn in code.
- **External assets:**
  - the AI-generated story images described above;
  - the three open-source font families listed below;
  - screenshots of our own prototype.

### Tools & licences (video)

| Tool | Version | Use | Licence |
|---|---|---|---|
| Remotion (`remotion`, `@remotion/cli`, `@remotion/media`) | 4.0.548 | Animation and rendering | Remotion License: free for individuals, for-profit organisations with up to 3 employees, and non-profits; otherwise a company licence is required |
| React, React DOM | 19.3.1 | Video components | MIT |
| Zod | 4.6.7 | Composition props schema | MIT |
| TypeScript | 5.9.3 | Source language | Apache-2.0 |
| playwright-core | 1.65.2 | Screenshots of our own prototype | Apache-2.0 |
| @fontsource: Hind Siliguri, Noto Sans Bengali, Galada | 5.3.0 | On-screen Bangla text | OFL-1.1 |
| edge-tts (Python) | 7.4.2 | Character voices (Microsoft Edge neural voices; Microsoft's terms apply to the service) | LGPL-3.0-only AND MIT |
| FFmpeg (gyan.dev full build) | 9.1 | Audio processing, loudness, muxing | GPL-3.0 (this build is configured with `--enable-gpl --enable-version3`) |
| Python | 3.14.6 | Production scripts | PSF License |
| NumPy | 2.4.6 | Music, ambience and SFX synthesis; mixing | BSD-3-Clause (bundled parts: 0BSD, MIT, Zlib, CC0-1.0) |
| SciPy | 1.18.0 | Audio filtering and synthesis | BSD-3-Clause |
| Pillow | 12.3.0 | Story-image checks | MIT-CMU |
| ChatGPT (OpenAI) | — | Planning, business model, script, production instructions, image generation | OpenAI Terms of Use |
| Claude (Anthropic) | — | Code, audio synthesis code, script editing and timing | Anthropic Terms of Service |


## Competition compliance

Aethermind 2026 rulebook Sections 3.2, 5.2, 5.3, 7.1 and 7.2: public repository created on or after 25 November 2026; only static frontend and documentation before 11 December 2026 at 12:00 PM Bangladesh time. If qualified and confirmed, functional development occurs 11 December noon–20 December 11:59 PM. Commit on at least 8 of the 10 build days; each registered coding contributor uses their own GitHub account. Demo Day code freeze: 21 December at 2:00 PM. No pre-written functional code or bulk upload of pre-built implementation.

## License

Original repository software and associated documentation are released under the [MIT License](LICENSE), copyright (c) 2026 Hood Research Department (DokanShathi). Third-party tools, services, fonts and media remain subject to their respective licenses and terms; the MIT license does not override them. Video tool versions and licensing details above are reported by the video production team, not independently verified.
