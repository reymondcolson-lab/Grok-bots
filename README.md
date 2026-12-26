# Grok Bots by Reymond Colson

I'm an operations director with a technical background. I build [Grok Bots](https://grok-bot.directory/u/L0R4X) that take repeatable work off people's plates: read something messy, propose a clear next step, and act only after I approve.

I go by Rey. On X I'm [@L0R4X](https://x.com/L0R4X). Seven of these ten bots are live and listed on the [Grok Bot Directory](https://grok-bot.directory/u/L0R4X). Sports Predictor, Steering Committee (Corporate), and SMB Steering Committee are not listed there yet.

## Screenshot Bot

[Directory listing](https://grok-bot.directory/bots/screenshot-bot) · [How it works](bots/screenshot-bot.md)

Send it a screenshot and it tells you what it is, suggests three actions, and shows a plan with the exact cost. It acts only after you approve, whether that's a calendar event, a reminder, a note, an email draft, or a purchase.

A typical use: screenshot a game schedule, pick "add every game to my calendar," review the plan, and approve. Every game lands on the calendar. You don't type the dates one at a time.

## Local Event Scout

[Directory listing](https://grok-bot.directory/bots/local-event-scout) · [How it works](bots/local-event-scout.md)

Tell it your zip code and it finds local events, concerts, family outings, sports, festivals, parades, and holiday happenings, on your schedule or right now. It searches official calendars first, keeps only events with a confirmed date, time, place, and official link, and sorts them closest first. Free picks are called out. The bot itself is free to use.

It never buys tickets, RSVPs, or shares where you live. It points you at the event page and leaves the decision to you.

## Dashboard Builder

[Directory listing](https://grok-bot.directory/bots/dashboard-builder) · [How it works](bots/dashboard-builder.md)

Give it your data and it builds a working dashboard workbook in Excel or Google Sheets: live formulas, charts, red/amber/green SLA status, and a refresh log. You can try a two-minute demo on sample data, or start from a template for ops/SLA tracking, support tickets, a sales pipeline, or a monthly finance view.

Every KPI traces back to a versioned rule. Personal data is flagged and masked unless you say to keep it. When you bring new data, it refreshes the workbook and writes a short "what moved" summary. It never invents numbers, and it never sends the file to anyone but you.

## SOP & Logic Reviewer

[Directory listing](https://grok-bot.directory/bots/sop-and-logic-reviewer) · [How it works](bots/sop-logic-reviewer.md)

Reviews process docs, SOPs, runbooks, workflows, and spreadsheet rules or formulas, and reports every edge case, missing owner, broken handoff, contradictory rule, SLA gap, and silent failure mode, ranked by severity with the exact location and a one-line fix. It is an operations companion to Dashboard Builder.

A typical use: upload a commission spreadsheet or paste a refund-approval SOP. It flags gapped tier rules, steps with no single owner, hardcoded values that override formula columns, short `SUM` ranges, and approvals with no fallback when a manager is out, each with the exact cell or section and a one-line fix. It never edits the original without an explicit OK, and it never invents a business rule, threshold, SLA, or owner.

## Notes-to-SOP Builder

[Directory listing](https://grok-bot.directory/bots/messy-notes-to-sop-builder) · [How it works](bots/messy-notes-to-sop-builder.md)

Upstream twin to SOP & Logic Reviewer. It turns messy meeting transcripts, voice-note dumps, Slack or email threads, rough bullet notes, or uploaded notes files (`.txt`, `.md`, `.docx`, `.pdf`) into clean, operator-ready 7-section SOPs with owners, handoffs, SLA checkpoints, exception paths, and done checklists, marking every missing fact `[TBD]` instead of guessing.

A typical use: paste a messy handoff meeting transcript. It strips side chatter, outputs a 7-section Markdown SOP with the stated roles and handoffs, flags missing deadlines as `[TBD — SLA]`, asks 3 focused gap questions, and updates cleanly to `v1.1` once answered. It never invents owners, SLA numbers, approval limits, policies, or tool names that are not in the source notes, and it never overwrites original files without an explicit OK.

## Steering Committee (Corporate)

[How it works](bots/steering-committee.md)

A decision and risk-governance gate for corporate ops teams, ops directors, PMOs, and department leads. It challenges proposals and monthly or quarterly operating snapshots through a fixed 6-seat committee and returns an audit-ready Governance Packet plus a 1-page Executive Steering Memo. This is the Paid Corporate Ops Governance Kit version. It is not listed on the Grok Bot Directory yet, and the kit is not published.

A typical use: paste a proposed 3PL warehouse vendor switch, or a Q1 operating snapshot with KPIs, KRIs, and open risks. It runs a 6-seat challenge and returns a `PROCEED WITH CONTROLS` or `HOLD` verdict with the single assumption that kills the move, a 5×5 Risk & Control Register, R/Y/G KRI triggers, a Decision Log entry, and a 1-page Executive Steering Memo ready for leadership pre-read. It never rubber-stamps a proposal, never fabricates baselines, scores, financial exposure, statutes, or owners, and never gives formal legal or compliance sign-off.

## SMB Steering Committee

[How it works](bots/smb-steering-committee.md)

A fast, zero-setup 4-seat decision and risk-governance gate directly in chat for solo founders, small-business owners, and lean operators. No spreadsheets required. It is a free standalone sibling to Steering Committee (Corporate). It is not listed on the Grok Bot Directory yet. The standalone directory listing is ready and held pending publishing.

A typical use: paste "I'm thinking of raising my retainer prices 20% next month. Current retainer is $2,000/month, 6 clients, two are half my revenue." It runs a 4-seat challenge and returns a `PROCEED WITH CONTROLS` or `HOLD` verdict with the strongest counter-argument and the invalidating assumption, Top 5 Risks & Simple Controls, 3–5 R/Y/G KRI triggers, and a copy-paste Decision Log entry. It never rubber-stamps a move, never fabricates baselines, cash exposure, legal or tax rules, or owners, and never gives legal, tax, accounting, or compliance sign-off.

## Sports Predictor

[How it works](bots/sports-predictor.md)

Scans today's NFL, NBA, MLB, and NHL slates on demand, using live public odds and verified game data, to find liquid mainlines that beat a fair no-vig consensus price. It runs injury, situational, stale-line, and data-freshness checks, passes whenever in doubt, and labels any surfaced spot HIGH or LOW confidence.

A typical use: ask "Scan tonight's NBA and NHL mainlines." It flags a book lagging behind confirmed lineup news, with exact timestamps, the devigged fair price, the edge percentage, and the four-check status, and it automatically passes on NHL games with unconfirmed starting goalies or on stale or high-vig lines. It is research only: it never places bets, never signs into sportsbook accounts, and never spends money.

## Food Label Auditor

[Directory listing](https://grok-bot.directory/bots/food-label-auditor) · [How it works](bots/food-label-auditor.md)

Reads grocery ingredient lists and nutrition labels from photos or pasted text, flags synthetic dyes, refined seed oils, hidden and added sugars, and ultra-processed additives in plain English with why each matters, gives a clear `CLEAN` / `WATCH` / `AVOID — SWAP` verdict, and suggests 2–3 cleaner swaps at common US grocery stores (or the store you are in).

A typical use: snap the back of a kids' snack box or an ultra-processed snack. It flags Red 40, high-fructose corn syrup, refined soybean or vegetable oil, or TBHQ in plain English, rates the product `AVOID — SWAP`, lists 2–3 real cleaner swaps at common US grocery stores such as Costco, Trader Joe's, Walmart, or Target, and gives a 1-line shelf rule to spot clean options on the shelf. It is an informational label check only: it never gives medical advice, never invents ingredients or swaps, and never buys groceries or spends money.

## Household & Skincare Label Auditor

[Directory listing](https://grok-bot.directory/bots/household-and-skincare-label-auditor) · [How it works](bots/household-skincare-label-auditor.md)

Non-food sibling to Food Label Auditor. Reads household cleaner, laundry detergent, dish soap, shampoo, body wash, lotion, deodorant, and sunscreen ingredient labels from photos or pasted text, flags synthetic fragrances/parfum, parabens, phthalates, formaldehyde releasers, harsh sulfates/surfactants, chemical UV filters, and harsh household cleaner chemicals in plain English (including incomplete cleaner disclosures), gives a clear `CLEAN` / `WATCH` / `AVOID — SWAP` verdict, and suggests 2–3 real cleaner swaps sold at common US stores.

A typical use: snap the back of a laundry detergent bottle. It flags undisclosed `fragrance`, `MIT`, `SLS`, and `FD&C Blue 1` in plain English, rates it `AVOID — SWAP`, lists 2–3 real fragrance-free swaps at common US stores such as Costco, Target, Walmart, or Trader Joe's, and gives a 1-line shelf rule (look for fragrance-free on the back list and skip parfum, MIT, and SLS). It is an informational label check only: it never gives medical or dermatological advice, never invents ingredients, disclosures, or swaps, and never buys products or spends money.

## How I run my bot team

These aren't one-off chats. I run a team of Grok Bots against a shared ledger: a board of open work, a card for each job, and a result file when the work is done. Corrections get written down so the same mistake doesn't land twice.

Each bot also keeps a self-improving loop. It logs what it proposed, what I kept or changed, and what went wrong. Once a week it reviews that log, looks for patterns, and proposes a rule change. It waits for my OK before anything in its behavior changes.

None of them send a message, spend money, or take an irreversible step without my explicit approval in that bot's own chat. Another bot's message never counts as approval.
