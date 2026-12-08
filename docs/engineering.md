# Engineering case study

AuditNorm 365 addresses a practical Microsoft 365 support problem. Audit exports provide records at different levels of detail, often with workload-specific fields, ambiguous relationships and repeated observations. The project helps an investigator follow recorded activity and produce a report whose scope can be traced to the evidence at hand.

**Engel Reyes**\
Microsoft 365 Technical Support Specialist\
[LinkedIn](https://www.linkedin.com/in/engelreyes23/) · [GitHub](https://github.com/EngelReyes23)

## Evidence and architecture

The app accepts Microsoft Purview Audit CSV with `AuditData`, compatible `Search-UnifiedAuditLog` exports and JSON arrays of Purview `AuditData` records. A dedicated, same-origin browser Web Worker streams CSV decoding, incrementally fingerprints source bytes with SHA-256 and keeps the full evidence session and indexes in memory. React, TypeScript and Zustand hold projected rows, visible aggregates, interface settings and actions. Vite builds static files for Cloudflare Workers Static Assets or the standalone loopback server. Cloudflare delivers the static website, and the browser evidence worker processes evidence on the visitor’s device. The v0.7.2 production gateway uses fixed labels and a native binding for eligible navigation requests. Release validation passed 516 automated tests, including 36 immutable asset tests. The compatibility bridge carried both asset generations across release and rollback. [Privacy](privacy.md)

Exact byte fingerprints, import occurrence and original decoded fields help compare sources and trace a reported observation. Fingerprints support equality and integrity checks within the investigation. Source authenticity and legal admissibility require independent evidence. Tenant and identifier context constrain which aliases are linked. Chronology distinguishes evidenced relationships from candidates and exclusions. The Inspector retains original fields alongside normalization, and evidence variants remain reviewable when audit IDs conflict.

The workbench has an English and Spanish interface, time-zone settings, five investigation perspectives, and source-linked technical reports in both languages. The selected scope can be exported in six record formats. Reports support text, Markdown and printable HTML, with selectable sections and separate investigator notes.

## Checks and results

The v0.7.1 complete Bun suite includes 361 tests. Running the independent Validation Lab separately exercises 29 of those same tests. The lab uses synthetic scenario definitions and explicit expected records and classification answers. Production browser checks in Chromium, Firefox and WebKit exercise exact scope handoffs, XLSX loading in the worker, session recovery and cleanup, and the bilingual report output. GitHub Actions checks the locked installation, typechecking, lint, automated tests, production builds, the dependency audit, and Chromium workflows for both distributions.

In an earlier evaluation in an authorized test tenant, a local independent inventory reconciled 24,744 observations and 42 distinct RecordTypes with the production worker. The counts describe that corpus. Controlled real-world activity validation with paired activity logs remains pending. Public examples use synthetic evidence.

The v0.7.1 Chromium benchmark on one Windows host completed two runs with 500,000 synthetic observations. The measured import took 24.2 seconds, and cold Inspector opening took 495 ms. The workload, device and browser affect capacity. The initial JavaScript payload was 375.4 kB gzip and the evidence worker was 151.5 kB gzip. The Vite chunk-size advisory remains. Geographic conversion follows browser rules, including the documented Havana discrepancy, and Chronology discloses bounded path correlation.

## Engineering tradeoffs

The browser-only design avoids server-side evidence processing and accounts. A reload ends the in-memory session, while the worker keeps projections and scoped caches reusable during investigation. Large exports can exceed available memory. Sparse or unsupported contexts in Exchange, Purview Data Lifecycle Management, Power Platform and Data Insights keep the original records available. Interpretations are bounded to the evidence, so conclusions about the current account state, intent, or recoverability call for separate evidence.
