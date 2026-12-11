# SpectraPulse — Customer Instrument Status & Spares Dashboard

A single-file interactive dashboard prototype (Module 8 A9) helping customers see instrument status/health and spare-parts inventory between service visits, instead of relying only on engineers' service reports.

**Sample data only.** This public build contains invented DEMO instruments (DEMO-1001–DEMO-1004) and sample parts/stock. No real serial numbers, service history, or inventory data are included. Uploads work in-browser for the session only and are not saved or sent anywhere.

## Features

- Fleet table: every instrument's status (Healthy / Needs attention / Critical, as of last service report), last service, next PM due, breakdowns and durations; expand a row for breakdown chart, history and summary approval
- Breakdown Analytics: history per year, frequency per instrument, duration per breakdown job, parts used to repair, most frequent breakdown type grouped by part — All instruments or per serial
- PM Due: all instruments in one table (All / Overdue / Due within 30 days / OK), next PM auto-calculated as latest PM + 12 months, Record PM with consumables kit and scope-of-work checklist
- Inventory: spares + consumables, auto-deduction from uploaded service reports (by Qty; blank Part From deducts, explicit Thermo/Warranty/NA does not), deduplicated so re-uploads don't double-count, negative/low/out-of-stock flags
- Service-data upload: CSV/Excel, original report format or dashboard template, with an automation summary of every deduction
- Plain-language summary panel: draft generated from the latest record, engineer edit / approve & publish / send back (sample template draft — no live GenAI model connected)
- Chatbots: built-in rule-based "Ask SpectraPulse" assistant answering from the dashboard's live data (status, PM due, stock, breakdowns) plus general troubleshooting checks, and a Tidio chat widget

## Run it

Open `index.html` in a browser, or use the GitHub Pages link. No build step or server needed. A downloadable sample service-data CSV is available inside the dashboard to try the upload flow.

## Honest limitations

- Status is as of the last service report, not live telemetry.
- The summary draft and built-in assistant are rule/template-based; no live Generative AI model is connected in this prototype. Engineer approval is required before publishing a summary.
- Session-only: reloading restores the sample baseline.
