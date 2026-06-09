---
title: Error and Fix Log
---

# Error and Fix Log

Use this log for mistakes, failed commands, broken assumptions, bugs, and how they were identified and fixed. This is not a blame log. It is a future-time-saver.

| Date | Error / Issue | How It Was Identified | Fix / Response | Follow-up |
|---|---|---|---|---|
| 2026-06-09 | No project errors yet. | Initial planning setup only. | Created a placeholder log. | Start recording issues during audit and migration. |
| 2026-06-09 | GitHub push failed because the local remote used SSH without a recognized key. | `git push` returned `Permission denied (publickey)`. | Switched the local `origin` remote from SSH to HTTPS. | Push again after confirming the correct repository owner/name and GitHub authentication. |
