# Subcontractor COI & Insurance Compliance Tracker

A free, in-browser compliance board for general contractors and project coordinators. Keep every subcontractor's certificate of insurance (COI) on one register, see who is cleared, expiring, expired, short on limits or endorsements, or recommended for a payment hold, and draft the renewal or hold email in one click.

**Live tool:** https://maplineops-coi-tracker.pages.dev/ (Cloudflare Pages project `maplineops-coi-tracker`)

![Subcontractor COI register with the 18-sub sample project](docs/desktop.png)

## Features

- **Subcontractor COI register** with subcontractor, trade, project, contact, and four coverages: General Liability, Workers' Comp (including statutory limits), Commercial Auto, and Umbrella / Excess, each with its per-occurrence limit, policy number, and expiration date.
- **Endorsement checks** for Additional Insured and Waiver of Subrogation.
- **Configurable project requirements:** review date, which coverages are required, minimum limits, endorsement requirements, and two payment-hold rules.
- **Status badges:** Compliant, Expiring <60d, Expiring <30d, Expired, Coverage Gap, and Payment Hold Recommended. When a hold is recommended, the underlying reason (Expired or Coverage Gap) is shown beneath it.
- **Sample project** with 18 fictional subcontractors on a commercial GC job, plus a blank-register toggle.
- **CSV import** (comma, semicolon, or tab; replace or append) and **audit-ready CSV / JSON export** with computed status, days to expiry, and issues. Spreadsheet formula injection is neutralized on export.
- **Email drafts** for COI requests, renewal reminders, expired or missing COI payment holds, missing endorsements, and coverage corrections, with copy and "open in email app" actions. Nothing is sent from the page.
- **Local persistence** in the browser's local storage. Register data is processed on the device and never uploaded.

## Status rules

Review date = D. Days = expiration date − D. A policy is treated as in force through its expiration date.

| Status | Rule |
|---|---|
| Payment Hold Recommended | By default, a required coverage is expired or not on file. Optionally, limit or endorsement gaps also recommend a hold. |
| Expired | A coverage on file ended before D (shown as the main badge when hold recommendations are off). |
| Coverage Gap | A required coverage is not on file, has no readable expiration, or is below the minimum limit; or a required Additional Insured / Waiver of Subrogation endorsement is not confirmed. |
| Expiring <30d | Earliest expiration is 0–30 days away. |
| Expiring <60d | Earliest expiration is 31–60 days away. |
| Compliant | Everything required is on file, meets minimums, has required endorsements, and expires in more than 60 days. |

## Privacy

Your subcontractor register, policy details, and exports stay 100% in your browser; page views use cookieless Cloudflare Web Analytics and Google Fonts.

## Disclaimer

Informational only — not legal or insurance advice. This tracker organizes the certificate details you enter. It does not verify coverage with any insurer or interpret policy language. Mapline Ops is not affiliated with, endorsed by, or sponsored by ACORD, Procore, BuildingConnected, Compliance Depot, or any insurance carrier or agency. ACORD® is a registered trademark of ACORD Corporation.

## Mobile

<img src="docs/mobile.png" alt="Subcontractor COI register on a mobile phone" width="320">

## Guides

- [All guides](guides/index.html)
- [ACORD 25 COI Audit Checklist for Subcontractors](guides/acord-25-coi-audit-checklist/index.html)
- [Subcontractor Workers' Comp Audit Exposure](guides/subcontractor-workers-comp-audit-exposure/index.html)

## Run locally

~~~bash
python3 -m http.server 8000
# open http://localhost:8000
~~~

## Files

~~~
.
├── index.html    # App markup, styles, and logic (single file, no build step)
├── sample/       # Downloadable sample COI register CSV
├── robots.txt
├── guides/         # Guides hub and 2 SEO guides
├── sitemap.xml
├── docs/         # Screenshots used in this README
├── LICENSE
└── README.md
~~~

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
