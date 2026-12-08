# AuditNorm 365

**Microsoft 365 Audit Log Explorer**

**Normalize. Explore. Investigate.**

AuditNorm 365 is a free, independent Microsoft 365 audit log explorer. It normalizes supported Microsoft Purview Audit exports, including SharePoint and OneDrive activity, so you can inspect the original evidence, follow recorded events and create technical reports in English or Spanish. All evidence processing runs in your browser. The app requires no account.

| Start here | Details |
| --- | --- |
| Visit AuditNorm 365 | [English website](https://auditnorm365.engelreyes23.workers.dev/) · [Sitio en español](https://auditnorm365.engelreyes23.workers.dev/es/) |
| Launch the application and synthetic demo | [Open AuditNorm 365](https://auditnorm365.engelreyes23.workers.dev/app/) · [English demo](https://auditnorm365.engelreyes23.workers.dev/app/?lang=en&demo=synthetic) · [Demostración en español](https://auditnorm365.engelreyes23.workers.dev/app/?lang=es&demo=synthetic) |
| Quick starts | [English](docs/quick-start.md) · [Español](docs/quick-start.es.md) |
| Web documentation | [English](https://auditnorm365.engelreyes23.workers.dev/docs/) · [Español](https://auditnorm365.engelreyes23.workers.dev/es/docs/) |
| Engineering | [Architecture and validation](docs/engineering.md) · [Privacy](docs/privacy.md) |
| Releases and feedback | [Changelog](CHANGELOG.md) · [Security reporting](SECURITY.md) |

![AuditNorm 365 Overview showing 190 synthetic observations](screenshots/01-overview.png)

## Investigate exported records

- Import Microsoft Purview Audit CSV with `AuditData`, compatible `Search-UnifiedAuditLog` exports and JSON arrays of Purview `AuditData` records.
- Filter observations in Audit Explorer and open original evidence in the [Inspector](screenshots/02-original-evidence.png).
- Trace [entity history](screenshots/03-chronology.png), including recorded rename, move, deletion and restore activity. Choose oldest-first or newest-first in Observed History. Inspect [sharing and permissions](screenshots/04-sharing.png) events and keep unresolved relationships visible. Historical records cannot establish current effective permissions or whether an item can still be restored.
- Select exact observation membership for a [technical report](screenshots/05-technical-report.png) in English or Spanish, or one of six record export formats. The read-only source record and reference support review of the conclusion.

[Chronology, oldest first](screenshots/chronology-oldest-en-light-desktop.png) · [Chronology, newest first](screenshots/chronology-newest-en-light-desktop.png) · [Cronología móvil](screenshots/chronology-newest-es-dark-mobile.png)

## How it works

React, TypeScript and Vite render the interface. A dedicated browser Web Worker fingerprints the input with SHA-256 and owns the evidence session in memory. Import occurrences, source locations and evidence variants support traceability. Scoped identity and resource keys help keep organizations and competing identifiers separate. The interface requests bounded projections rather than keeping a second copy of the source data.

The v0.7.1 Public Beta validation combines 361 Bun tests, including 29 independent Validation Lab tests, with production Playwright checks in Chromium, Firefox, and WebKit. A prior evaluation in an authorized test tenant covered 24,744 observations and 42 distinct RecordTypes. Controlled real-world activity validation remains pending. See the [case study](docs/engineering.md) for scope, results and limits.

The Cloudflare HTTPS gateway serves static files and receives ordinary website request and connection metadata. Imported evidence stays in the browser, and only interface preferences persist. Use synthetic inputs for feedback and issue examples. Report ordinary bugs and workflow feedback through GitHub Issues. Follow the [security policy](SECURITY.md) for sensitive findings.

## Creator

**Engel Reyes**\
Microsoft 365 Technical Support Specialist\
[LinkedIn](https://www.linkedin.com/in/engelreyes23/) · [GitHub](https://github.com/EngelReyes23)

AuditNorm 365 is an independent project. Microsoft product names describe compatibility. Microsoft does not sponsor or endorse this project. This companion contains documentation and synthetic media. Application source is maintained separately. [Third-party licenses](THIRD-PARTY-LICENSES.md) accompany the application.
