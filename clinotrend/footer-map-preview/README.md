# ClinoTrend footer map preview

Preview host only. Published 30 Nov 2026.

- Explainer: https://proposals.acreationc.com/clinotrend/footer-map-preview/
- Phone-width explainer: https://proposals.acreationc.com/clinotrend/footer-map-preview/phone.html
- Site preview root: https://proposals.acreationc.com/clinotrend/footer-map-preview/site/
- New footer: https://proposals.acreationc.com/clinotrend/footer-map-preview/site/#footer

This is not the live site. Do not deploy this folder to clinotrend-health.co.za.

The `site/` folder is a `VITE_PREVIEW=1` build of branch `footer-map-20261130` (commit b3290ec), with `PREVIEW_BASE=/clinotrend/footer-map-preview/site/`. Preview comment widgets were stripped so the footer is easier to review on a phone.

The explainer compares live footer screenshots (left) with the new footer (right), because the live site sends `x-frame-options: SAMEORIGIN` and cannot be framed from this host. It also has a tap list so the new Place ID directions links can be checked against the live coordinate link (which opens Girls Fly Africa).
