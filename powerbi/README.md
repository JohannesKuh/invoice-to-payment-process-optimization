# Power BI Reports

Two Power BI reports were built on the data model from [Notebook 10](../notebooks/10_powerbi_data_prep.ipynb). This folder contains the main report (`invoice_to_payment_report`) as a Power BI Project and as PDF, and the process map report as PDF only (`invoice_to_payment_process_map.pdf`). Both reports summarize the analysis and show what a monitoring view of the invoice-to-payment process could look like.

*Note on scope:* Both reports are static prototypes on a snapshot of the BPI Challenge 2019 log, not live operational support.

*Note on the data:* The repository contains no data. To refresh the report, run Notebooks 1–10 and set the `DataFolder` parameter to the `powerbi_data` output folder.

| File | What it is |
|---|---|
| `invoice_to_payment_report.pbip` | Main report as Power BI Project (PBIP), opens in Power BI Desktop |
| `invoice_to_payment_report.SemanticModel/` | Data model in TMDL: tables, Power Query, relationships, DAX measures |
| `invoice_to_payment_report.Report/` | Report definition in PBIR: pages and visuals as JSON |
| [`invoice_to_payment_report.pdf`](invoice_to_payment_report.pdf) | PDF export of the main report (5 pages) |
| [`invoice_to_payment_process_map.pdf`](invoice_to_payment_process_map.pdf) | PDF export of the process map report (2 pages) |
