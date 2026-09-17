---
title: "Platform Module: WordPress Migration"
status: draft
---

# Platform Module: WordPress Modernization & Migration Notes

Worked mechanics for [Phase 2: Modernize & Migrate](../phase-2-modernize-migrate.md) on WordPress specifically, drawn from the africannativeburialsct.org migration to Reclaim Hosting / Domain of One's Own (2026-09-12). Step numbers match the core document.

### Step 1 (managed installer)

Used the destination host's Installatron installer to create the new WordPress install before any content moved over. Confirmed after migration: a recurring backup schedule (1 weekly + 1 monthly) was active without any separate manual setup step.

### Step 2 (confirm actual access)

SSH access on the destination host turned out to be key-auth only (`server sent: publickey,gssapi-keyex,gssapi-with-mic`), so WP-CLI over SSH was never usable. Plain FTP had real trouble too — passive-mode connections got `ECONNREFUSED`, active mode failed outright behind NAT — and eventually started working again after several retries with no clean explanation. The host's browser-based File Manager (zip upload + extract) ended up the reliable path for the large `uploads/` transfer (~270MB). Losing WP-CLI access shaped everything in Step 4 below — no `wp search-replace`, so the domain replace had to be done by hand.

### Step 3 (verify import took effect) — the table-prefix trap

WordPress's data-store namespace is its table prefix (`wp-config.php`'s `$table_prefix`, default `wp_`). The destination host's installer had created the new install with a randomized prefix (`uh7o_`). A `mysqldump` import from a `wp_`-prefixed local site succeeded but changed nothing visible — the imported `wp_*` tables just sat there unused until `$table_prefix` was manually pointed at `uh7o_`.

**Checklist item this produced: always check `wp-config.php`'s `$table_prefix` against the actual table names in the database before assuming an import failed or a site is broken.**

### Step 4 (domain replace) — PHP's `serialize()` format

WordPress stores your old domain in plenty of places a simple find-and-replace handles fine — but also inside PHP's `serialize()` format, which encodes each string's exact byte length inline (`s:47:"..."`). The domain changed from a 47-character local URL to a 52-character production one, so any blind replace against a serialized value would leave the encoded length wrong and corrupt it.

Two real cases of live-used serialized data were found:
- `wp_options.widget_block` — an active block-widget option holding hardcoded `<img src>` URLs, serialized data embedded inside a much larger HTML string full of literal double-quotes — broke a naive quote-terminated regex, required reading exactly the declared byte length instead of stopping at the first `"`.
- `wp_postmeta` rows for a custom relationship-links field — the *same meta key* held a mix of PHP-serialized arrays, one row of plain JSON, and some plain HTML strings across different records. JSON and plain text are safe for a blind replace (no length prefixes); only the PHP-serialized rows needed the length-recompute treatment.

`wp_posts.post_content`/`post_excerpt`/`guid` are plain text (WordPress core never serializes these) and were safe for a straight `REPLACE()`. `wp_comments` and `wp_links` had no hits.

Fixed with hand-verified SQL `UPDATE` statements — computed and checked outside the database first, not run blind — rather than WP-CLI's `search-replace` (unavailable per Step 2) or a plugin. No premium search-replace plugin was used; the free tier of the common option (Better Search Replace) doesn't expose enough per-row dry-run detail to trust on data like this.

### Step 5 (cleanup)

Ten orphaned `wp_options` rows from long-removed plugins (a security plugin, an old migration-plugin run, an SEO plugin, an analytics plugin, a hosting-optimizer plugin, plus a prior theme's customizer settings) were found and deleted during migration prep — unrelated to the domain move itself, but discovered because the same database-auditing pass surfaced them.

### Step 6 (harden as follow-up) — table-prefix re-randomization

The Step 3 fix left the install running on the installer's default random prefix (`uh7o_`), which meant the *original* `wp_*` prefix sat unused — itself only a minor security regression (prefix randomization mainly deters generic bot SQL-injection scans, not targeted attacks), but tracked as a dated follow-up rather than left implicit. Completed a day later: all 12 tables renamed via a single `RENAME TABLE` statement in phpMyAdmin's SQL tab (phpMyAdmin has no bulk-rename UI action in the table list), `wp-config.php` updated to match, the old prefix's now-empty tables dropped, and a manual Installatron backup plus a `wp-config.php` file copy taken first as rollback points.

**Near-miss:** this rename was mistakenly run against the *local* development database first, before being redone correctly on production — harmless here since local isn't publicly exposed, but a reminder to double-check which environment's phpMyAdmin session is actually open before running structural changes like this.

### Step 7 (verify real content)

Verified post-migration: the homepage, the 506-entry People database listing, the 57-entry Bibliography listing, and individual Person profile pages, confirming both page templates and the underlying postmeta touched in Step 4 rendered correctly with working internal links and images.

### Step 8 (future domain change)

Still open for this project: DNS cutover from the current live production domain to this install will need the same serialized-safe domain replace done again, a different length delta (52 → 34 characters this time), previewed via a local `/etc/hosts` override before the public DNS change.

---

### WordPress-specific checklist additions

- [ ] Check `wp-config.php`'s `$table_prefix` against actual table names before assuming an import failed.
- [ ] Confirm whether WP-CLI is actually usable (SSH access, key vs. password auth) before planning the domain replace around it.
- [ ] Don't trust Better Search Replace's free tier (or similar) for anything beyond a simple, low-stakes replace — no per-row dry-run visibility.
- [ ] Check `wp_options`, `wp_postmeta`, `widget_block` options, and any custom fields storing arrays/links — not just `wp_posts` — for serialized data.
- [ ] After a table-prefix rename, confirm via phpMyAdmin's SQL tab (`RENAME TABLE`), not the per-table UI, which has no bulk action.
