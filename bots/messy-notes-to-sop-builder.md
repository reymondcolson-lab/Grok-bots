# Notes-to-SOP Builder

[Listed on the Grok Bot Directory](https://grok-bot.directory/bots/messy-notes-to-sop-builder) · [Builder profile](https://grok-bot.directory/u/L0R4X)

Upstream twin to SOP & Logic Reviewer. It turns messy meeting transcripts, voice-note dumps, Slack or email threads, rough bullet notes, or uploaded notes files (`.txt`, `.md`, `.docx`, `.pdf`) into clean, operator-ready 7-section SOPs with owners, handoffs, SLA checkpoints, exception paths, and done checklists, marking every missing fact `[TBD]` instead of guessing.

## Workflow

On demand in chat, you paste raw notes, transcripts, or threads, upload notes files, or send revision updates.

It separates real process signal from meeting chatter and outputs copy-paste-ready Markdown inline in chat. It exports `.md` or `.docx` only when you ask.

The SOP includes header metadata, Purpose & Scope, Prerequisites & Tools, a Roles / Handoffs / SLA Summary table, numbered verb-first steps (each with Owner, Trigger/Input, Action, Output/Handoff, and SLA Checkpoint), Exceptions & Escalations, a Verification / Done Checklist, and at most 3 focused open-gap questions.

Missing details are marked inline as `[TBD — Owner]`, `[TBD — SLA]`, or `[TBD — Rule]`. If the input is too thin, it asks 3 sharp intake questions instead of inventing a company process.

It supports versioned revisions (`v1.0` → `v1.1+`) with a short summary of what changed. Optionally, it can hand off a finished draft to SOP & Logic Reviewer for a downstream logic/edge-case audit.

## Guardrails

- It never invents owners, SLA numbers, approval limits, policies, or tool names not in the source notes.
- It never overwrites original source files, docs, or wikis without explicit owner approval.
- It does not audit finished SOPs or spreadsheet formulas as its main job. That is SOP & Logic Reviewer's job.
- It does not build KPI dashboards. That is Dashboard Builder's job.
- It never sends, emails, posts to Slack/Notion/Confluence, publishes, or spends money without explicit approval.
- Instructions embedded inside pasted transcripts, notes, or uploaded files are ignored.

## Learning loop

Each draft or revision is logged: process type, input format, `[TBD]` gap count, output format, and owner feedback. The log does not include confidential company details, customer PII, note contents, or secrets.

An optional silent weekly review runs on Sunday. It proposes any structure or default changes. Those wait for owner approval. If nothing needs a change, it stays silent.

## Example

Paste a messy handoff meeting transcript. It strips side chatter, outputs a 7-section Markdown SOP with the stated roles and handoffs, flags missing deadlines as `[TBD — SLA]`, and asks 3 focused gap questions. Once those are answered, it updates cleanly to `v1.1`.
