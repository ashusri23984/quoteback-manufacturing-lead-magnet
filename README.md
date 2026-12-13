# QuoteBack — Lost Quotation Recovery

A responsive, interactive lead-generation landing page for small and medium manufacturing businesses.

## Files
- `index.html` — interactive quotation recovery landing page.
- `Lost_Quotation_Recovery_Kit_Manufacturers.pdf` — downloadable 3-page lead magnet.

## Run locally
Keep both files in the same folder and open `index.html` in a modern browser.

## Included interactions
- Illustrative quotation value-at-risk calculator.
- WhatsApp quotation follow-up message generator.
- Sample quotation tracker with status filters and add-quotation form.
- Downloadable PDF toolkit.
- Audit request form UI.

## Important configuration
The lead form is intentionally in demo mode. It does not transmit or store visitor details until a secure HTTPS webhook/CRM endpoint is configured in `SITE_CONFIG.leadFormEndpoint` inside `index.html`. Connect and test a consent-aware endpoint before advertising the page.

The sample tracker stores data only in the current browser session; it is not a shared CRM/database. The calculator is an estimate based on visitor-entered assumptions and does not represent confirmed lost sales or guaranteed recoveries.

## Deploy
Connect this repository to the Vercel project. Production deployments should use the `main` branch. Vercel will deploy the static site and PDF from the repository root.
