# Quick start

AuditNorm 365 helps you investigate Microsoft 365 audit exports in your browser. Begin with the synthetic demo. It loads 190 observations across two synthetic files and needs no tenant or export.

1. In Audit Explorer, search `Q3 Budget`. Open a file record and use Chronology to trace its recorded rename and move. Review the organization, recorded identifiers and the source supporting any relationship.
2. Search `Vendor Contracts` for a folder history. Compare the recycling and restoration events and their recorded outcomes. Review what the imported records cover before drawing a conclusion about the lifecycle.
3. In Perspectives, open **Sharing & permissions**. Review related records and the unresolved observations. Open an event in the Inspector and use **Original record** to see original `AuditData`, source location and source SHA-256.
4. Select the supporting records in Audit Explorer. Open **Summary report**, choose **Technical investigation report**, add a short title and notes, and review its scope before downloading. Reports support text, Markdown and printable HTML. Record exports also support CSV, XLSX and JSON.

Use the Observed History ordering control to switch between oldest-first and newest-first. The app remembers your choice. The Chronology card for the current event reads **Open in Inspector**. Open the time zone picker from the toolbar or Settings to browse Latin America and the Caribbean, search for a country or city such as `Nicaragua` or `Managua`, or choose a fixed offset such as `UTC-06:00`. Geographic zones use the browser’s historical rules for each event. Fixed offsets stay constant year-round. Changing the display zone preserves the source timestamps and active filter intervals.

For your own investigation, export a CSV from Microsoft Purview Audit and retain its `AuditData` column. You can also import compatible `Search-UnifiedAuditLog` exports and JSON arrays of Purview `AuditData` records. Direct Microsoft Entra and Intune log downloads are outside the supported formats. Choose the files or drop them on the app. Review the import summary before investigating. [Microsoft export instructions](https://learn.microsoft.com/en-us/purview/audit-log-export-records)

Analysis runs locally in the browser. A reload or **Clear session** ends the investigation and retains interface preferences. Save needed exports first and handle them according to your data policy. Historical audit events describe recorded activity. Current permissions, recoverability, causation, message-level access and admissibility require additional evidence. [Privacy](privacy.md)

[Guía en español](quick-start.es.md)
