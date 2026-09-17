---
title: Write-Up Plan
---

# Write-Up Plan: Conservation Workflow Doc + Final Sabbatical Report

Plans the two remaining written deliverables against what the proposal promised and what has actually shipped. Written 2026-09-15, reconciling `Proposed Sabbatical Summer 2026...docx` (now filed at `~/Documents/Sabbatical Proposal - Accepted.docx`) against git history in `wp-content/`, `DEVELOPMENT-NOTES.md`, and this project's own memory of the work.

**Document locations, 2026-09-17:** proposal and final report both live in `~/Documents/` (institutional, outside any git repo); Document A's drafts now live in [`workflow/`](../workflow/README.md) in this repo.

## Reality check: status vs. the accepted proposal

The proposal (and this tracker) planned 9 active weeks, June 8-August 7, with a protected buffer to August 21. The actual heavy technical work — migration, table-prefix hardening, the WACZ preservation snapshot, and LOD Phase 1 — landed **September 12-14**, over a month past the planned end date. `work-log.md`, `decision-log.md`, and `risk-register.md` were only ever filled in on 2026-06-09 at initialization and were never updated as the real timeline diverged. Before either document below can cite real dates/effort, that gap needs at least a light backfill from git commit history — see Next Actions.

## Alignment: proposal's 4 core deliverables vs. actual state

| # | Proposed deliverable | Status | Evidence |
|---|---|---|---|
| 1 | Live, modernized, securely-hosted site on a CCSU Library-affiliated platform | **Substantially done** | Migrated to Reclaim Hosting/DoOO at `ccsulibrary.digital` (2026-09-12); table prefix hardened to `pgxkk_` on local+prod (2026-09-13). Open gap: DNS cutover of the public `africannativeburialsct.org` domain to this install hasn't happened; old-host decommission undecided. |
| 2 | Complete archival/preservation deposit in CTDA | **Not started** | A local WACZ preservation snapshot (key-pages + full 535-page crawl) is complete (2026-09-14) as an interim safety net — that is *not* a CTDA submission. The "next concrete step" (email ctda@uconn.edu re: membership/eligibility) was identified but, as of this writing, not yet sent. |
| 3 | Sample dataset enriched for Schema.org/Wikidata/AI-readiness | **Partially done** | schema.org `Person` JSON-LD shipped and verified live for a 12-person sample (2026-09-13, `inc/person-jsonld.php`). Wikidata: deliberately deferred — decided *against* bulk-uploading individual person records (see rationale in `decision-log.md`-style reasoning captured in project memory); only a single Wikidata item for the site/project itself was recommended, not yet created. The event-model/API layer (LOD Phase 2) hasn't started. |
| 4 | Digital Conservation Workflow & Sustainability Plan (reusable template) | **Not written** | This is Document A below. |

Stretch deliverables (conference proposal, draft article) — not started.

## Document A: Digital Conservation Workflow & Sustainability Plan

**Audience:** external/reusable. Per the proposal's Section V, this is meant to be shared under a Creative Commons license as a template for other CCSU/university DH projects — it's the "Document and Scale" objective, not an internal log.

**Where it should live:** this GitHub Pages workspace (`_config.yml`/`_layouts` are already set up for exactly this) as a new top-level page linked from `index.md` and `README.md` — not folded into the internal planning logs, which should stay private working notes.

**Structure** (mirrors the proposal's own four-phase hypothesis, so the finished doc reads as validating — or honestly qualifying — that hypothesis):

1. **Overview** — what this template is for, the pilot project it came from, and (briefly) how the actual timeline diverged from the plan.
2. **Phase 1: Assess & Stabilize** — methodology: site inventory, local dev environment setup, stakeholder consultation approach. Source: `DEVELOPMENT-NOTES.md` "Site inventory" + "Local dev environment" sections.
3. **Phase 2: Modernize & Migrate** — the migration playbook. Source: `DEVELOPMENT-NOTES.md` "Migration to Reclaim Hosting" section, which is already close to template-ready prose (the table-prefix mismatch gotcha, the SSH/FTP dead ends, the serialized-data search/replace method) — mainly needs generalizing from "what we did" to "what to do."
4. **Phase 3: Preserve & Archive** — the WACZ crawl method (wget + wacz, the Cloudflare user-agent gotcha, batch/verify approach) as a reusable technique, plus the CTDA deposit process once it exists.
5. **Phase 4: Enrich & Structure** — the LOD approach: two-vocabulary-layer decision, the `record_designation`/`preferred_label` naming split, the decision to defer bulk Wikidata uploads. Source: project LOD memory + `DEVELOPMENT-NOTES.md` LOD section.
6. **Risks & decision framework** — a generalized version of this project's risk register and decision log, reframed as reusable guidance ("things to decide early," "risks to watch for") rather than a this-project log.
7. **Reusability checklist** — the actual artifact another DH project owner would use to apply this workflow to their own at-risk site.
8. **Appendix: tooling reference** — specific commands/tools that worked (wget+wacz over browsertrix, textutil for docx, phpMyAdmin-based serialized-safe replace, etc.).

**Known blocker:** section 4 (Preserve & Archive) can't be fully written until the CTDA deposit actually happens. Recommend drafting it now with the WACZ work done and CTDA marked "in progress," rather than blocking the whole document on an outreach email that hasn't been sent yet.

## Document B: Final Report for Sabbatical Leave Outcomes

**Audience:** institutional — whoever CCSU's sabbatical/leave process reports to. Different register from Document A: direct, evidence-based, structured to let a reviewer check delivered-vs-promised at a glance.

**Where it should live:** private, not this public workspace — likely a `.docx` submitted the same way the original proposal was, not published to GitHub Pages.

**Structure** — mirror the proposal's own section numbering directly, so it reads as a point-by-point response to the accepted proposal:

- **I-III.** Title, purpose/hypothesis restated, prior-knowledge section — largely unchanged from the proposal; brief.
- **IV. What was actually done, phase by phase, vs. what was proposed** — the core section. Use the alignment table above. Be candid about the timeline slip (the "why" — field school, IST 790, family obligations, technical complexity, whatever actually happened — needs to come from you; I won't invent a reason).
- **V. Value delivered** — same three audiences the proposal used (University, Discipline, Students), now backed by evidence instead of projections.
- **VI. Outcomes** — walk through the proposal's 5 outcome bullets one by one, each marked done / partial / pending, with a concrete plan and target date for anything still open (CTDA, DNS cutover, conference proposal, article).
- **New: Lessons learned / recommendations** — honest gap-to-reality reflection. This section doubles as raw material for Document A's "risks & decision framework" section, so drafting it helps both documents.

## Sequencing

1. **Backfill `work-log.md`** from git commit history (dates/messages already exist; hours can't be reconstructed but dates and content can) — both documents need real dates to cite.
2. **Draft Document A's Phases 2-4 first** — the source material already exists almost verbatim in `DEVELOPMENT-NOTES.md` and project memory, so this is the lowest-effort, highest-completeness starting point.
3. **Resolve or explicitly status the two open items** (CTDA outreach email, DNS cutover) — both proposal deliverables 1 and 2 hinge on them, and both documents will read as unfinished until at least a decision is made to report them as "in progress with a target date" rather than silently omitted.
4. **Draft Document B**, using Document A's phase write-ups as the technical backbone for its Section IV, and the alignment table for Section VI.
5. **Decide on stretch items** (conference proposal, article) — attempt before submitting the report, or explicitly list as future work in Section VI.

## Open questions — resolved 2026-09-15

- **Deadline:** report needs to go in now; can't wait for CTDA/DNS to resolve first. Reported to the **Provost's office and the Faculty Sabbatical Committee**.
- **Reason for timeline extension (for Section IV):** family needs, plus technical challenges specifically around the CTDA deposit process.
- **Stakeholder meetings (CTDA follow-through, DNS cutover decision):** outreach sent 2026-09-17 — meeting request to Dr. Hermes and C. Jewell (ABGA) re: migration/cutover, and an email to Michael Howser (CTDA) requesting **restored** access to ABGA's existing CTDA section (not a new-member inquiry — ABGA had a section there before). Still awaiting responses/scheduling as of this writing.

**Document B — draft updated 2026-09-17:** `~/Documents/Sabbatical Final Report - Draft 2026-09-17.docx` (supersedes the 2026-09-15 draft, which was removed). Deliberately saved outside this repo (which has a public GitHub remote, `sclappccsu/summer-sabbatical-2026`) rather than in `planning/`, since this report is institutional/private. Mirrors the proposal's own section numbers (I-VII, with a new "Lessons Learned" section); CTDA and DNS cutover are reported as open items with outreach already sent 2026-09-17 (meeting request to Hermes/Jewell; restore-access request to CTDA's Michael Howser), not silently omitted. Needs: a fill-in date at the top, and a read-through before submission — still no word on submission mechanics/deadline as of this writing.

## Next actions

- [ ] Read over the draft final report and fill in the submission date.
- [ ] Once stakeholder meetings are scheduled, update the report's two open-item rows with actual target dates before submitting (or note in the cover email that dates will follow).
- [ ] Backfill `work-log.md` session log from `wp-content` git history (mechanical — can be done immediately).
- [ ] Start Document A, Phase 2 section (migration) — richest existing source material.
