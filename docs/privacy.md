# Privacy behavior

Trazivio uses the browser File API to read evidence and computes source SHA-256 fingerprints in a dedicated local Web Worker. The worker owns committed records, original decoded fields, filenames, fingerprints and analytical indexes in memory. The interface keeps transient metadata, filters, bounded projections and reports in memory. Production scripts, styles, fonts, previews and the favicon come from the same origin. XLSX loads on demand from that origin. External references open on user action with no referrer.

Cloudflare receives ordinary website requests and connection metadata, including IP addresses, user agents and requested paths and queries. Its HTTPS gateway redirects plaintext requests and serves static files over HTTPS. The gateway does not read request bodies. Trazivio has no account, server-side evidence processing or evidence upload. The application uses no injected analytics or tracking. Evidence-derived state, imported filenames and resource identifiers stay out of site metadata and URLs.

The only persistent app storage is the `m365-audit-explorer:prefs:v1` localStorage entry. It contains language, summary language, theme, text size, table density, time zone, clock preferences, sidebar state and inspector width. The application uses no connector cache, cookies, service worker, session storage or evidence database. The public landing page theme control applies to the open page.

Clear session terminates the worker, rejects pending work, resets session state, revokes download links and invalidates earlier filter restoration actions. Worker transport loss discards the published session and allows a fresh import. The direct demo opens in a new tab. Loading the demo into an active application session uses the same import and confirmation flow as other files. Clipboard, downloads and system memory have separate lifecycles. Clearing the session cannot retract saved files or guarantee forensic erasure.

Document CSP blocks connections. The standalone server and the public hosting configuration apply an independent worker response policy that permits same-origin JavaScript modules and blocks connections. Public HTTPS verification happens during deployment acceptance.

CSV formula protection is enabled by default for record exports and covers imported headers and values. Original values can be exported by explicit choice. XLSX writes strings as text cells and HTML escapes evidence. Treat downloaded evidence and reports as sensitive regardless of format.

Large or adversarial exports can exhaust browser resources. For large investigations, divide the source into date-bounded batches and account for available memory. The browser’s Intl time-zone data determines display conversion. The available audit records, fields and logging coverage limit what can be concluded.
