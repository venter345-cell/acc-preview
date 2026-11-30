# ClinoTrend enhanced conversions preview

Preview host only. Published 30 Nov 2026.

- Explainer: https://proposals.acreationc.com/clinotrend/ec-leads-preview/
- Phone-width explainer: https://proposals.acreationc.com/clinotrend/ec-leads-preview/phone.html
- Site preview root: https://proposals.acreationc.com/clinotrend/ec-leads-preview/site/
- Booking confirmed: https://proposals.acreationc.com/clinotrend/ec-leads-preview/site/booking-confirmed/
- Message sent: https://proposals.acreationc.com/clinotrend/ec-leads-preview/site/message-sent/

This is not the live site. Do not deploy this folder to clinotrend-health.co.za. GTM is not changed here.

The `site/` folder is a `VITE_PREVIEW=1` build of branch `enhanced-conversions-leads-20261130` (commit 70a5c02), with `PREVIEW_BASE=/clinotrend/ec-leads-preview/site/`. Preview builds do not send tags or user data (IS_PREVIEW).

The explainer compares live screenshots (left) with the preview pages (right), because the live site sends `x-frame-options: SAMEORIGIN` and cannot be framed from this host. A simulated demo shows the `ct-ec-user` stash and `gtag('set', 'user_data', …)` call. The demo does not send anything to Google.
