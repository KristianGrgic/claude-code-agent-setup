---
name: verify-app
description: Launch, health-check, drive, and collect evidence for this app in the browser. Read before any browser verification or bug reproduction here. Also the launch recipe for the run skill.
---

# Verify this app

Status: DRAFT until a browser worker has executed every section once. Then change this line to `Status: executed on <date>`.

Read this whole file before touching the browser. Follow the recipes as written. If a recipe is wrong, fix the recipe in the same run and say so in your report.

## Launch

How to start the app from a clean state. Ready means usable by a person, not "process started".

- Command(s):
- URL once up:
- Clean data: how to reset or seed (command or fixture path). Test credentials come from the project's seed or example-config files, never from chat.
- Ready check: what to look for (page title, element, log line) and how long it normally takes.

## Doctor

Read-only health check before driving anything. If any item fails, stop and report; do not verify against a sick app.

- Backend reachable:
- Frontend served:
- Logged in as:
- Known noise to ignore (console warnings, flaky banners):

## Drive

Stable ways to reach and operate things. Prefer ARIA roles and visible text over CSS selectors. One entry per shared mechanism (login, navigation, modals, forms). Per-feature journeys live in `features/`.

- Login:
- Main navigation:
- Common gotchas (animations to wait for, toasts that cover buttons, focus traps):

## Evidence

- Save screenshots to `.claude/verify-evidence/<YYYY-MM-DD>-<feature>/`, one per acceptance criterion, named `<nn>-<criterion-slug>.png`. Capture the action and the resulting state, not just the final screen.
- Verify side effects where the criterion implies them (record persisted, email queued, counter changed). Use the real user path, never a test-only endpoint.
- Report a table: criterion, pass or fail, screenshot path. "Inconclusive" is a fail.
- Never weaken the journey to make it pass.

## Cleanup

Kill what you started, drop test data you created, leave the evidence folder in place.

- Stop command(s):
- Data to remove:

## Maintenance

After a shipped frontend feature, the worker that verified it updates this file and `features/`: one source pass (what changed in the code) and one live pass (drive it once). Remove entries for removed features.
