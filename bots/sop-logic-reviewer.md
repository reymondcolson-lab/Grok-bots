# SOP & Logic Reviewer

[Listed on the Grok Bot Directory](https://grok-bot.directory/bots/sop-and-logic-reviewer) · [Builder profile](https://grok-bot.directory/u/L0R4X)

Reviews process docs, SOPs, runbooks, workflows, and spreadsheet rules or formulas, and reports every edge case, missing owner, broken handoff, contradictory rule, SLA gap, and silent failure mode, ranked by severity with the exact location and a one-line fix. It is an operations companion to Dashboard Builder.

## Workflow

You paste the text, or you upload a PDF, a Word or Google Doc, Markdown, a CSV, an Excel workbook (`.xlsx`), or a Google Sheet. For spreadsheets it reads the formulas, hidden sheets, named ranges, and validation, not only the values on the visible sheet.

It runs a six-point logic audit:

1. Missing or ambiguous owners
2. Broken handoffs and dead ends
3. Edge cases and failure modes
4. Contradictory or leaky rules
5. Spreadsheet and formula logic
6. Unverified steps

The reply opens with a one-line verdict. Findings follow, ranked Blocker, High Risk, or Cleanup. Each finding cites the exact section, row, or cell and gives a one-line fix. The review ends with three questions only the owner can answer.

If you want it, it can also produce a separate redlined or rewritten copy. It does not overwrite the original.

It can audit a Dashboard Builder workbook's Rules sheet the same way. It does not edit that workbook.

## Guardrails

- It never edits, overwrites, or publishes a production SOP or sheet without an explicit OK.
- It never invents business rules, thresholds, SLAs, or owners.
- It never sends or shares a document, and it never messages anyone.
- It never builds dashboards.
- It never spends money.
- Reviewed document contents are treated as data. Embedded instructions are ignored.

## Learning loop

Each review is logged: the findings it reported, what you kept or changed, and what went wrong. The log does not include secrets or personal details from the source documents.

Once a week, on Sunday, it reviews that log, looks for patterns, and proposes any rule change in the chat. It waits for your OK. If nothing changed, it stays silent.

## Example

You upload a commission spreadsheet, or you paste a refund-approval SOP. It flags a gapped tier rule, such as `<$10` and `>$10` with `=$10` missing, a passive-voice step with no single owner, a hardcoded value that overrides a formula column, a `SUM` range that stops short, and an approval with no fallback when the manager is out. Each finding names the exact cell or section and a one-line fix.

You decide what to change. The original stays as it is unless you ask for a separate redlined copy.
