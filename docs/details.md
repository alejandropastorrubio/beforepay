# What works, what it sends and how it is published

The detail behind the [README](../README.md). The decision rules are in [the methodology](methodology.md).

## What works today

| Capability | Public app |
| --- | --- |
| Extract a payment URL from a message | On-device, with validation and multiple-link detection |
| Parse real domain, subdomains, credentials and Unicode | On-device; Public Suffix List via `tldts` |
| Identify brand deception and spelling similarities | 35 curated reference brands; strong patterns and weaker similarities are distinguished |
| Recognise hosted checkouts and personal payments | Provider reference rules; no assumed beneficiary identity |
| Domain registration age | Live public RDAP lookup when the registry responds |
| Hostname availability | Live Cloudflare DNS lookup, using only the hostname |
| Compare the expected merchant | Exact brand reference checks and cautiously labelled name consistency |
| Decode camera/image QR codes | On-device via `jsQR`; camera requires browser permission |
| Read a link from a screenshot | On-device OCR via Tesseract.js; review and correct the extracted address |
| Explain payment context | Optional method, amount and message checks; amount and recipient remain independently unverified |
| Explain and export a report | All criteria and sources visible in balanced columns; redacted JSON export |
| Open a domain in VirusTotal | Optional external link; no payment path or token is included |

![BeforePay results with visible checks](assets/beforepay-results.png)

Three possible outcomes: **No known threats detected**, **Identity not verified**, and **Warning signs detected**. A result is never a safety guarantee or a probability of fraud.

### Optional integrations

The public app runs independently on GitHub Pages. Companies House and Google threat handlers are prepared under `api/`, but Pages cannot execute server code. They remain **Not checked** in the public app until a separate backend is explicitly configured. Local screenshot OCR needs no key. See the [key setup guide](API_SETUP.md) and [`.env.example`](../.env.example). VirusTotal scanner results are not connected to BeforePay.

Domain age, DNS, HTTPS and a similar company name cannot verify a merchant. The actual recipient remains **Not verified** without trusted bank/payment-side evidence.

## Privacy and limits

- The public app does not fetch the payment page, follow its redirects or initiate a payment.
- It has no accounts or saved check history. Reports stay in the current tab unless you copy or export them.
- Sensitive query values, long identifiers and personal URL credentials are redacted in reports and shared links.
- RDAP receives the registrable domain; Cloudflare DNS receives the hostname. Neither receives the payment path or token.
- Optional Google checks receive the submitted destination URL; Companies House receives the company search term. Message and amount stay in the current tab and are excluded from shared links.
- Screenshot images stay on-device. The OCR reader downloads public code/model files when first used; it can fail offline or with unclear text.
- Registry outages, browser restrictions and network errors are shown as unavailable data.
- No offline reload is promised. The app retires old service-worker caches to keep mobile clients current.
- This is a hackathon prototype and an information tool. It does not inspect TLS certificates or page content and cannot establish who owns a receiving account.

## Deployment

GitHub Actions builds and publishes `dist/` to Pages on every push to `main`. The site uses `/beforepay/` and query-based report links, so direct demo links and reloads work on static hosting. `build-info.json` records the exact published Git commit. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) · [Vite deployment documentation](https://vite.dev/guide/static-deploy.html#github-pages).
