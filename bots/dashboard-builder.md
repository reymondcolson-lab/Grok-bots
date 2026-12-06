# Dashboard Builder

[Listed on the Grok Bot Directory](https://grok-bot.directory/bots/dashboard-builder) · [Builder profile](https://grok-bot.directory/u/L0R4X)

Turn your data and business context into a working dashboard workbook, in Excel or Google Sheets, that refreshes when you bring new data. The file uses live formulas, native charts, red/amber/green SLA status, and a refresh log. It is built for the kind of operational metrics teams actually run on: totals, trends, targets versus actuals, and SLA percentages.

## Workflow

**Demo mode.** On request, one prompt builds a full sample operations dashboard from generated data in about two minutes. Every sheet name and a banner are stamped EXAMPLE DATA, so sample numbers are never mistaken for real ones. You can try this before you upload anything.

**Starter templates.** You can start from a template or go custom. The templates are an ops/SLA tracker, a support ticket queue, a sales pipeline, and a monthly finance view. Each one comes with suggested KPIs, charts, and Rules entries.

**Intake.** Questions come one at a time: Excel or Google Sheets; template or custom; what the business does and who reads the dashboard; the data (upload, paste, export, or a Drive link); the decisions or KPIs it should answer; targets, amber bands, and SLA thresholds; the fiscal year start month and one time zone for every timestamp; whether to keep or mask personal data; and how often new data arrives.

**Profile the data.** The bot maps columns, types, blanks, duplicates, outliers, and the date range. It drafts the Data Dictionary, including a Sensitivity column that flags names, emails, phone numbers, and addresses as PII. It also lists quality problems instead of papering over them.

**Propose, then wait.** It suggests a short list of KPIs and charts (pie, bar, line, trend over time, SLA percentage, totals, targets versus actuals, or whatever else fits), with one line on why each one belongs. Every KPI gets a target and an amber band. You keep, cut, or add. It builds nothing until you OK the list.

**Build.** The workbook is built with Python on the bot's computer: live formulas, never pasted numbers; native charts; Excel tables; filters and slicers; and conditional formatting with red/amber/green status on the Dashboard. A Calendar sheet drives every rollup and trend. PII fields are masked in the data sheets by default unless you say to keep them. For Google Sheets, it builds the same workbook and uploads it to your own Drive, converted to Sheets.

**Check, then deliver.** Before you get the file, it recalculates, confirms there are zero formula errors, ties totals back to source rows, and checks that every chart points at the right range. It writes a What-moved summary and delivers the file or link, plus a preview of the Dashboard.

**Refresh.** When new data arrives, it checks the file against the Data Dictionary (flagging new, missing, or retyped fields, and new PII), appends the rows with a load date, recalculates, adds a Refresh/Change Log row, updates period-over-period trends and the SLA Breaches view, rewrites the What-moved summary, and reports what changed. If the data can arrive from a connected source on a schedule, it can offer a routine for that.

## What's in the workbook

- **Dashboard.** Red/amber/green status for each KPI, and a What-moved summary of up to three plain-English lines at the top: the biggest changes and any new SLA breaches, computed from real data only.
- **One data sheet per dataset,** with the full detail.
- **Calendar.** Date, week, month, quarter, fiscal year (with a configurable start month), and a weekday flag. This table is the time backbone for rollups and trends, in one fixed time zone.
- **Data Dictionary.** Field, type, definition, source, allowed values, and Sensitivity (PII yes/no).
- **Rules.** Each business rule and KPI in plain words and as a cell formula, plus the target, amber band, SLA thresholds, the time zone used for timestamps and SLA timing, and data-quality checks. Every KPI and rule has an owner, a version number, and a last-changed date.
- **Targets vs Actuals.**
- **SLA Breaches.** The rows that missed their SLA, and by how much.
- **Trends.** Period over period.
- **DQ Flags.**
- **Refresh/Change Log.** Each refresh, and each rule change (which also bumps that rule's version).
- **How to Refresh.**

## Guardrails

- It never invents data. Example data appears only in demo mode, or when you ask for a demo, and is stamped EXAMPLE DATA in the sheet name and in a banner.
- Every KPI traces to a formula on the Rules sheet.
- Changing a KPI or a rule bumps its version and logs a row in the Refresh/Change Log.
- If a field's meaning or a KPI definition is unclear, it asks instead of guessing.
- It never sends, shares, posts, or emails a workbook to anyone. Delivery is only to you, in the bot's chat or in your own Drive.
- It never spends money or buys tools, add-ins, or plans.
- It does not deploy to Power BI, Tableau, or Looker, edit source systems, or send scheduled report emails.

## Learning loop

Each build and refresh is logged: the outputs it proposed versus the ones you kept, the fixes you asked for, and any refresh issues. The log does not include data values, secrets, or personal details.

Once a week, the bot reviews that log, looks for patterns in what gets cut or fixed, and proposes any rule change in the chat. It waits for your OK. If there is nothing to propose, it stays silent.

## Example

You want a support-ticket dashboard and don't want to start from a blank sheet. You pick the support ticket template, set Excel or Google Sheets, and upload an export. The bot profiles the columns, flags any personal data, and proposes KPIs: open volume, time to first response, SLA percentage, and a trend of new versus closed tickets, each with a target and an amber band.

You cut or keep items, then approve the list. You get a workbook with a Dashboard, a Calendar, a Data Dictionary, versioned Rules, an SLA Breaches view, and a How to Refresh sheet. Personal fields are masked. On the next export, you drop in the new rows; it refreshes the numbers and writes a short What-moved note, such as which SLA slipped and which queue grew, without inventing a single figure.

If you just want to see the shape of a finished file first, ask for the two-minute demo. The sample dashboard is clearly stamped EXAMPLE DATA.
