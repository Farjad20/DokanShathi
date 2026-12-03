# DokanShathi — Aethermind 2026 Round 1

Bangla-first, responsive, interactive frontend-only UI mockup for neighborhood FMCG retailers in Bangladesh. This submission demonstrates the proposed product; it is not a working business accounting system.

## Open the prototype

Open `index.html` in a modern browser. No installation, dependencies, accounts, API keys, build command or external services are required. All HTML, CSS, icons and presentation JavaScript are included in one file. The default view is Bangla; use EN to inspect the English interface. The Bangla voice transcript remains Bangla by design. The home screen includes a reset-demo button, which resets the prepared in-memory sample states. Refreshing the page also resets them.

## Suggested demonstration

1. Start from the Bangla homepage. Expand the service grid to show all 20 services.
2. Tap the voice hero. Tap the microphone five times to reveal the prepared multi-item purchase conversation, and confirm the sample record.
3. Continue to Inventory. The sample purchase is 2 kg potatoes at BDT 30, 3 kg onions at BDT 60 and 10 Milk Vita 500 ml packs at BDT 45: total BDT 690. Inventory shows 7 kg potatoes, 10 kg onions and 15 Milk Vita packs. Sample cash changes from BDT 20,000 to BDT 19,310.
4. Open Demand Forecast from Inventory, then Stock Balance and Smart Buy. The prepared plan uses BDT 11,310 safe budget (19,310 minus 5,000 supplier obligations and 3,000 reserve), BDT 10,745 planned expenditure and BDT 565 remaining. Save the sample plan to see Advice History; no order or payment is made.
5. Open Expiry Forecast to see the separate Aarong batch example (4 packs at risk, BDT 160 potential loss). Open Cash Forecast to see the sample seven-day closing balance of BDT 16,310.
6. Reset before each independent walkthrough: manual sale (3 kg potatoes, BDT 150), manual purchase (25 Aarong 500 ml packs, BDT 1,000), full Baki repayment (BDT 1,200), and supplier payment (BDT 1,000). Review and explicitly confirm; inspect the prepared stock, cash, history or ledger views. New sample entries can be undone in History.
7. From the account menu, open Subscription. Shathi is free forever; Shathi Pro is proposed at BDT 399 per month. Switch the demo plan to see the free-plan preview and premium prompts. No subscription or billing is actually activated. Default Pro preview access simply makes the complete demonstration easy to explore.

## Scope and assumptions

- Round 1 static UI mockup only. No backend, database, database schema, network API, AI/ML implementation, real microphone capture, SMS delivery, account authentication, purchases, payments or persistent business records.
- Presentation state switches between prepared sample scenarios and displays their illustrative arithmetic. It is not a general transaction engine. The key transaction forms contain fixed sample data to prevent inconsistent results. Other operational forms show a review and confirmation preview without changing financial totals. Historical correction is illustrative; newly demonstrated entries have reversible sample states.
- Inventory baseline BDT 48,600 represents the example shop, with a subset of 8 out of 24 items shown. Sample purchases add their stated purchase cost; the 3 kg potato sale uses the original stock cost of BDT 35/kg (FIFO sample assumption), deducting BDT 105 inventory value.
- The rice planning target is a revised demonstration assumption of 58 kg (28 on hand plus a 30 kg planned purchase), so Stock Balance and Smart Buy agree. Other stock targets and forecasts are prepared examples, not fitted predictions or optimized recommendations. An over-budget example cannot be selected as a plan.
- The manual purchase sample uses Aarong 500 ml, Dhaka Dairy, cash, batch AARONG-D, expiry 12 December 2026. This resolves the original form's ambiguous default product. The separate voice purchase uses Milk Vita 500 ml. The repayment example uses BDT 1,200 to illustrate debt reaching zero and reminders stopping for that customer.
- Sample business date: 2 December 2026. Pricing is proposed; voice and SMS usage allowances are not finalized. Free voice features and premium predictive/automatic-SMS features follow the supplied two-tier subscription plan.
- Tables scroll horizontally on narrow displays. The interface is bilingual, but the scripted spoken dialogue remains in Bangla. Accessibility and cross-browser/device certification are not claimed.

## Deploy using GitHub Pages

1. Use a public team repository created on or after 25 November 2026, as required by the rulebook. If a qualifying repository already exists, use it instead of creating another one.
2. Upload `index.html`, `README.md`, and `LICENSE` to the repository root on the main branch. Include only static UI and documentation before the permitted build phase. If your team has used additional tools, add them to the disclosure below.
3. In repository Settings → Pages, select **Deploy from a branch**, select `main` and `/(root)`, and save. If the repository uses a different default branch, select it instead.
4. Once GitHub reports the deployment is ready, open the published URL in a private/incognito browser. Verify the Bangla home, voice flow, subscription and Smart Buy. Use the actual published Pages URL for the Round 1 prototype submission and the repository URL for the code-repository submission.
5. If Pages is unavailable, the same single-file frontend can be deployed on another permitted static host. Do not enable any backend, databases or AI integrations before the permitted build phase.

## Testing performed

Automated Chromium UI checks rendered all 38 destination routes in both language modes at 320, 390 and 1366 CSS-pixel widths (228 route/viewport/language combinations), with no detected document-level horizontal overflow or JavaScript exceptions. Click tests covered all 20 expanded homepage services, account menu and sign-out, the eight scripted voice scenarios, nine secondary form previews, manual sale/purchase, repayment and supplier payment, consent opt-out, Smart Buy review/selection, plan switching, history correction, and search filtering/no-results. These checks used the HTML loaded directly into a local Chromium test page; public hosting, other browsers and physical devices still need verification.

## AI and third-party tool disclosure

The prototype design and frontend source were created/refined with AI assistance, including ChatGPT and Figma's design/AI tools; Figma and Copy to Figma were used in the earlier design workflow. Browser checks used Chromium and Playwright. The final frontend has no external runtime library or AI API dependency. Illustrative business data and scripted conversations are samples, not measured user outcomes. The team should add any other tools, AI-generated media, datasets or assets actually used before submission. Label fully AI-generated image/video assets in accordance with the rulebook; the submitted HTML does not depend on such media.

## License

MIT (see `LICENSE`). The team should confirm the copyright holder and ensure it has rights to all materials it publishes.
