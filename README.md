# Trazivio

**Trace events. Understand evidence.**

Trazivio is a local-first audit investigation tool for Microsoft 365 administrators, support engineers, and investigators who work with exported audit records. Explore recorded activity, reconstruct file, folder and identity histories, inspect original evidence, and assemble source-linked technical reports directly in your browser. It is free to use, with an English and Spanish interface and reports, light and dark themes, and no account required.

| Start here | Details |
| --- | --- |
| Visit Trazivio | [English website](https://trazivio.engelreyes23.workers.dev/) · [Sitio en español](https://trazivio.engelreyes23.workers.dev/es/) |
| Launch the application and synthetic demo | [Open Trazivio](https://trazivio.engelreyes23.workers.dev/app/) · [English demo](https://trazivio.engelreyes23.workers.dev/app/?lang=en&demo=synthetic) · [Demostración en español](https://trazivio.engelreyes23.workers.dev/app/?lang=es&demo=synthetic) |
| Quick starts | [English](docs/quick-start.md) · [Español](docs/quick-start.es.md) |
| Engineering | [Architecture and validation](docs/engineering.md) · [Privacy](docs/privacy.md) |
| Releases and feedback | [Changelog](CHANGELOG.md) · [Security reporting](SECURITY.md) |

![Trazivio Overview showing 190 synthetic observations](screenshots/01-overview.png)

## Investigate exported records

- Import Microsoft Purview Audit CSV with `AuditData`, compatible `Search-UnifiedAuditLog` exports and `AuditData` JSON arrays, or supported Microsoft Entra sign-in and audit and Microsoft Intune audit JSON exports.
- Filter observations in Audit Explorer and open original evidence in the [Inspector](screenshots/02-original-evidence.png).
- Trace [entity history](screenshots/03-chronology.png), including recorded rename and move activity. Inspect [sharing and permissions](screenshots/04-sharing.png) and keep unresolved relationships visible.
- Select exact observation membership for a [technical report](screenshots/05-technical-report.png) or one of six record export formats. The read-only source record and reference support review of the conclusion.

## How it works

React, TypeScript and Vite render the interface. A dedicated browser Web Worker fingerprints the input with SHA-256 and owns the evidence session in memory. Import occurrences, source locations and evidence variants support traceability. Scoped identity and resource keys help keep organizations and competing identifiers separate. The interface requests bounded projections rather than keeping a second copy of the source data.

Public beta validation combines 304 Bun tests, including 26 independent Validation Lab tests, with production Playwright checks in Chromium, Firefox, and WebKit. A prior evaluation in an authorized test tenant covered 24,744 observations and 42 distinct RecordTypes. Controlled real-world activity validation remains pending. See the [case study](docs/engineering.md) for scope, results and limits.

The Cloudflare HTTPS gateway serves static files and receives ordinary website request and connection metadata. Imported evidence stays in the browser, and only interface preferences persist. Use synthetic inputs for feedback and issue examples. Report ordinary bugs and workflow feedback through GitHub Issues. Follow the [security policy](SECURITY.md) for sensitive findings.

Created and maintained by [Engel Reyes](https://github.com/EngelReyes23). Trazivio is independent. Microsoft names describe compatibility. This companion contains documentation and synthetic materials. Application source is maintained separately. [Third-party licenses](THIRD-PARTY-LICENSES.md) accompany the application.
