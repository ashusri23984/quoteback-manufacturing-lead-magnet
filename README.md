# QuoteBack — Lost Quotation Recovery

A responsive, interactive lead-generation landing page for small and medium manufacturing businesses.

## Files
- `index.html` — interactive quotation recovery landing page.
- The downloadable 3-page lead magnet PDF is currently hosted on the original Vercel deployment and linked from the landing page.

## Run locally
Open `index.html` in a modern browser. The PDF download link uses the hosted PDF URL, so it requires internet access.

## Included interactions
- Illustrative quotation value-at-risk calculator.
- WhatsApp quotation follow-up message generator.
- Sample quotation tracker with status filters and add-quotation form.
- Download link for the PDF toolkit.
- Audit request form UI.

## Important configuration
The lead form is intentionally in demo mode. It does not transmit or store visitor details until a secure HTTPS webhook/CRM endpoint is configured in `SITE_CONFIG.leadFormEndpoint` inside `index.html`. Connect and test a consent-aware endpoint before advertising the page.

The sample tracker stores data only in the current browser session; it is not a shared CRM/database. The calculator is an estimate based on visitor-entered assumptions and does not represent confirmed lost sales or guaranteed recoveries.

## Deploy
This repository is linked to the Vercel project `quoteback-manufacturing-lead-magnet-git`. Push changes to `main` to trigger a production deployment.
