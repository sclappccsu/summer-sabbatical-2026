---
title: Design Choices Log
---

# Design Choices Log

Use this log for project management, preservation, data, and technical design choices. This is also the place to record choices that are practical but not ideal.

| Date | Area | Choice | Why | Tradeoff / Caution |
|---|---|---|---|---|
| 2026-06-09 | Project tracking | Use plain Markdown files in the workspace. | Easy to edit, durable, portable, and not dependent on a separate tool. | Less automated than a spreadsheet or project management app. |
| 2026-06-09 | Schedule | Keep August 10-21 as buffer rather than planned core work. | Real flexibility is needed for family needs, IST 790, stakeholder delays, and technical surprises. | Core deliverables must stay tightly scoped through August 7. |
| 2026-06-09 | Technical posture | Modernize only what is needed to keep the site reliable and preservable. | The priority is working code and preservation, not a full rebuild. | Some older patterns may remain if they are functional and low risk. |
| 2026-06-09 | Public access | Plan for either current-domain pointing or CCSU Library URL, pending stakeholder discussion. | Keeps the migration technically flexible and politically/socially careful. | DNS and public messaging may need a late-stage decision. |
| 2026-06-09 | Data enrichment | Treat Schema.org/Wikidata work as a documented sample, not full dataset conversion. | The accepted outcome says sample dataset; full conversion may exceed the summer capacity. | The sample must be chosen carefully enough to be meaningful. |
| 2026-06-09 | Website | Publish from the repository root instead of creating a separate `docs/` copy. | The existing planning Markdown files stay canonical and render directly through GitHub Pages. | Public/private visibility must be handled carefully. |
| 2026-06-09 | Scheduling | Use an optional `.ics` calendar import for tentative work blocks. | Calendar events can provide reminders and be moved easily inside Google Calendar. | Imported calendar events are not Google Tasks and should not replace checklist updates. |
