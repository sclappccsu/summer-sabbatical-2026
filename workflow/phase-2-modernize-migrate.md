---
title: "Phase 2: Modernize & Migrate"
status: draft
---

# Phase 2: Modernize & Migrate

Moving a legacy digital humanities site off an at-risk host (a private/personal account, an unsupported CMS version, a departing faculty member's server) onto stable, institutionally-managed infrastructure. This is usually the most technically intensive phase, and the one most likely to silently corrupt data if rushed.

*Platform-specific mechanics referenced below live in a separate module — see [WordPress Migration Notes](platform-notes/wordpress-migration.md) for how this project executed each step. If you're migrating a different platform, the step-numbers here are the hooks to write your own module against.*

### Step 1: Install through the host's managed installer, not a raw file copy

If your destination host offers a managed app installer, use it to create the new site — even though you're about to overwrite its content with your migrated data. Installing this way means the new site is backup-managed from day one, rather than becoming backup-managed only after someone remembers to configure it later.

### Step 2: Confirm your actual access before assuming a toolchain works

Don't assume shell access, a CLI tool, or FTP all work the way they do on your local machine. Test each one directly and early — the failure modes are often silent or misleading (a "successful" connection that just doesn't do what you expect) rather than a clean error. Whatever access you actually end up with shapes which of the later steps are even available to you — know this before you plan the rest of the migration around a tool you haven't confirmed works.

### Step 3: Export and import your data, then verify it actually took effect

A raw data export/import works fine even without an ideal toolchain. But **a "successful" import is not the same as an import that's actually being used** — if your destination platform's installer created the new site under its own internal configuration (a different table prefix, namespace, or identifier than your import assumes), your imported data can sit alongside it, completely unused, while the site keeps showing the installer's default content.

**Checklist item this produces: always check your platform's active configuration against what's actually in your imported data store before assuming an import failed or a site is broken.**

### Step 4: Treat the domain/URL replace as a data-integrity problem, not a text-replace problem

Many CMS platforms store structured or list-like values using a serialization format that encodes exact string length or byte offsets inline (PHP's `serialize()` is one common example). If your new domain or URL is a different length than the old one — which it almost always is — a blind text replace leaves that encoding wrong and **silently corrupts the data** (often surfacing later as broken widgets, missing values, or truncated content, not immediately).

Before running any replace:
1. Search your data store for everywhere the old domain actually appears — don't assume it's confined to the obvious content fields.
2. For each hit, check whether it's inside a length-sensitive serialized format, or plain text.
3. Plain text fields are safe for a straight replace.
4. Serialized/length-prefixed fields need the encoding recomputed, not just the text swapped. Use length-aware tooling built for your platform's format; a plain text-replace function does not do this correctly.
5. Don't assume a single field or column is *purely* one format — the same field across different records can mix serialized, JSON, and plain-text values. Check each hit's actual format rather than trusting the field name.

### Step 5: Clean up while you're in there, but keep it separate from the migration itself

A legacy site accumulates dead weight — remnants left behind after removing old extensions/plugins, orphaned configuration records, stale cache directories. Migration is a natural time to find this, since you're already auditing the data, but treat cleanup as its own tracked step, not something silently folded into the migration diff.

### Step 6: Harden as a deliberate follow-up pass, not part of the original migration

Once the site is stable on the new host, consider what security posture changed. A default install often ships with predictable defaults (a default internal identifier, a default credential) that are easy to fix once, but easy to forget if not tracked as an explicit, dated action item — and easy to run against the wrong environment if you're not careful which admin session is open.

### Step 7: Verify functionality against real content, not just "the homepage loads"

Check the pages and features that depend on the data you just moved and rewrote — not just that the site renders at all.

### Step 8: Treat any further domain change (e.g. a later public DNS cutover) as a repeat of Step 4, not a new problem

If the migrated site is meant to eventually take over a *different* public domain than the one you migrated to (common when moving off a legacy host in stages), that's the same data-integrity domain-replace problem again, with a new length delta. Preview it locally (a temporary hosts-file override pointing the public domain at the new server) before flipping public DNS, so any issue surfaces before real visitors hit it.

---

### Phase 2 pitfalls checklist

- [ ] Confirmed actual shell/CLI/FTP access works before planning around it — don't assume.
- [ ] Checked your platform's active configuration against your imported data before concluding an import failed.
- [ ] Identified every place in your data store the old domain appears, not just the obvious content fields.
- [ ] Checked each hit for a length-sensitive serialized format before running any replace — length-aware tooling only, never a blind text-replace.
- [ ] Confirmed no single field mixes serialized/JSON/plain-text formats without checking each record.
- [ ] Took a backup immediately before any structural change to the data store.
- [ ] Verified the *correct* environment (local vs. production) is targeted before running structural changes.
- [ ] Verified real content pages post-migration, not just that the homepage renders.
- [ ] Logged security-relevant shortcuts as an explicit, dated follow-up rather than leaving them implicit.
