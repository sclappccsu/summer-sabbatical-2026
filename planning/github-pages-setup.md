---
title: GitHub Pages Setup
---

# GitHub Pages Setup

This repository is prepared to publish as a GitHub Pages site from the repository root.

## Recommended GitHub Settings

1. Push this workspace to a GitHub repository.
2. In GitHub, open the repository settings.
3. Go to **Pages**.
4. Choose **Deploy from a branch**.
5. Choose the branch that holds this work.
6. Choose the repository root as the publishing source.
7. Save the settings and wait for GitHub Pages to build.

## Why Publish From Root?

Publishing from the root lets the planning Markdown files remain the editable source of record. The same files can be viewed in GitHub, edited in GitHub, rendered by GitHub Pages, and updated locally from Codex.

## Editing Workflow

| Need | Where to Edit |
|---|---|
| Change project scope or timeline | `planning/sabbatical-project-tracker.md` |
| Check off weekly work | `planning/weekly-checklists.md` |
| Record hours | `planning/work-log.md` |
| Add a risk | `planning/risk-register.md` |
| Record a decision | `planning/decision-log.md` |
| Record practical design choices | `planning/design-choices-log.md` |
| Record mistakes and fixes | `planning/error-fix-log.md` |
| Save future ideas | `planning/suggestions-backlog.md` |

## Visibility Caution

If the GitHub Pages site is public, treat it as public scholarship and project documentation. Keep internal operational details out of the published files.

Do not publish:

- Passwords, API keys, database credentials, SSH details, or tokens.
- Registrar, DNS, hosting control panel, or admin account details.
- Private stakeholder contact information.
- Security weaknesses before they are fixed.
- Sensitive notes that should remain between stakeholders.

## Private Working Notes

If private notes are needed, use one of these safer patterns:

- Keep private notes out of the repo entirely.
- Keep private notes in a separate private repository that does not publish Pages.
- Keep public-facing summaries in this site and detailed technical credentials in a password manager or institutional documentation system.

## Custom Domain

The sabbatical planning site does not need a custom domain. If one is ever used, configure it separately from the African/Native Burials CT production website domain so planning documentation cannot be confused with the public historical site.

