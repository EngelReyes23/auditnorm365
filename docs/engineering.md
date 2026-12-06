# Engineering case study

AuditNorm 365 addresses a practical Microsoft 365 support problem. Audit exports provide records at different levels of detail, often with workload-specific fields, ambiguous relationships and repeated observations. The project helps an investigator follow recorded activity and produce a report whose scope can be traced to the evidence at hand.

Engel Reyes, a Microsoft 365 Support Engineer, created and maintains AuditNorm 365. His work on the project focuses on practical troubleshooting, audit normalization, and keeping each investigation traceable to its imported evidence. [LinkedIn profile](https://www.linkedin.com/in/engelreyes23/) · [GitHub profile](https://github.com/EngelReyes23)

## Evidence and architecture

The app accepts Microsoft Purview Audit CSV with `AuditData`, compatible `Search-UnifiedAuditLog` exports and JSON arrays of Purview `AuditData` records. A dedicated, same-origin browser Web Worker streams CSV decoding, incrementally fingerprints source bytes with SHA-256 and keeps the full evidence session and indexes in memory. React, TypeScript and Zustand hold projected rows, visible aggregates, interface settings and actions. Vite builds static files for Cloudflare Workers Static Assets or the standalone loopback server. Cloudflare delivers the static website, and the browser evidence worker processes evidence on the visitor’s device.

Exact byte fingerprints, import occurrence and original decoded fields help compare sources and trace a reported observation. Fingerprints support equality and integrity checks within the investigation. Source authenticity and legal admissibility require independent evidence. Tenant and identifier context constrain which aliases are linked. Chronology distinguishes evidenced relationships from candidates and exclusions. The Inspector retains original fields alongside normalization, and evidence variants remain reviewable when audit IDs conflict.

The workbench has an English and Spanish interface, time-zone settings, five investigation perspectives, and source-linked technical reports in both languages. The selected scope can be exported in six record formats. Reports support text, Markdown and printable HTML, with selectable sections and separate investigator notes.

## Checks and results

The 0.6.0 release candidate passed 276 automated Bun tests, including 26 independent Validation Lab tests. The public beta added 28 HTTPS gateway tests. The rebrand added 21 legacy redirect and asset retention tests, the search update added six indexing and response-header cases, and the Chronology and time zone update added ten cases, for a total of 341. The lab uses synthetic scenario definitions and explicit expected records and classification answers. Production browser checks in Chromium, Firefox and WebKit exercise exact scope handoffs, XLSX loading in the worker, session recovery and cleanup, and the bilingual report output. GitHub Actions checks the locked installation, typechecking, lint, automated tests, production builds, the dependency audit, and Chromium workflows for both distributions.

In an earlier evaluation in an authorized test tenant, a local independent inventory reconciled 24,744 observations and 42 distinct RecordTypes with the production worker. The counts describe that corpus. Controlled real-world activity validation with paired activity logs remains pending. Public examples use synthetic evidence.

## Engineering tradeoffs

The browser-only design avoids server-side evidence processing and accounts. A reload ends the in-memory session, while the worker keeps projections and scoped caches reusable during investigation. Large exports can exceed available memory. Sparse or unsupported contexts in Exchange, Purview Data Lifecycle Management, Power Platform and Data Insights keep the original records available. Interpretations are bounded to the evidence, so conclusions about the current account state, intent, or recoverability call for separate evidence.
