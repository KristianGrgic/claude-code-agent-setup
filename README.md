# My Claude Code agent setup

This is the global configuration I use with Claude Code. It lives in `~/.claude` on my machine and applies to every project. It turns one Claude session into a coordinator that plans, delegates to role-specific subagents, and checks their work before anything is called done.

Everything here is copied unchanged from my real config. Only this README is new.

This is only the global layer. Each project can add its own `.claude/` config on top, such as the per-project `verify-app` skill described below, and project-level configs may include additional skills.

## What is in here

| File | What it does |
|---|---|
| `CLAUDE.md` | Global instructions: work modes, orchestration, planning, delivery workflow, reporting format, writing rules. |
| `agents/implementer.md` | Writes the code and tests for one delegated part of a change. |
| `agents/reviewer.md` | Read-only bug review of a diff against its spec. |
| `agents/fit-reviewer.md` | Read-only review that asks what a maintainer would delete or ask to change. |
| `agents/browser-verifier.md` | Drives the real app in a browser against acceptance criteria, one screenshot per criterion. |
| `agents/test-runner.md` | Runs an existing test suite and reports the real output. Fixes nothing. |
| `templates/verify-app-SKILL.md` | Template for a per-project `verify-app` skill: how to launch, health-check, drive and collect evidence for that app. |
| `templates/verify-app-features/README.md` | Template for the per-project feature map the browser verifier follows. |
| `diagram-cheatsheet.md` | A short reference for drawing inline diagrams, used instead of the visualization tool's long built-in guide. |

## How it works

1. **The main session coordinates, workers implement.** The main loop reads the spec, explores the codebase, writes the plan, delegates, verifies and reports. It writes feature code itself only when briefing a worker would cost more than the change (a one-line fix, a config value, a rename).

2. **Plan first.** Any change that touches more than one file, adds a migration or changes a public API gets a plan before work starts: a plain problem statement, at most five numbered steps with the owning worker, a Conventions table (each convention backed by two example files from outside the feature) and an Additions table (everything new, each row traced to the ticket or to a decision of mine).

3. **Each role has its own agent file and model.** The role table in `CLAUDE.md` maps implementer, reviewer, fit reviewer and planning to Opus, and test running, searches and routine browser checklists to Sonnet. The model is passed explicitly on every agent call, because leaving it out silently inherits the main-loop model. A role moves up to Opus if its Sonnet results are caught wrong twice.

4. **Delegation briefs are complete.** Every brief carries the goal, exact file paths, a file to mirror, the conventions and additions tables, acceptance criteria with test cases and the command to run, and a scope boundary. Workers do not talk to each other; all coordination goes through the coordinator.

5. **Delivery workflow.**
   - Test cases are derived from the spec before delegating. Regression tests are run before and after the fix, with both outputs cited. A test that would still pass if every imported function returned nothing is rewritten or deleted.
   - A separate reviewer, given the spec and the diff but never the coordinator's conclusions, hunts for bugs. Findings are sorted into Act on, Consider and Dismissed, with a cost test so rare, mild issues add no code. At most two review rounds per feature.
   - A separate fit reviewer then looks at the final diff for things that should not be there: breaks from conventions, code a library already provides, additions not in the plan, dead code, needless defensive code, size.
   - Frontend changes are checked by a browser verifier against a checklist, with one screenshot per criterion saved to disk. Each project keeps a `verify-app` skill and feature map, created from the templates here by the first browser run and updated after each shipped feature.
   - Bugs are reproduced first (failing test or browser screenshot), the root cause is stated, then fixed.

6. **Two work modes.** Careful is the default. Fast mode, only when I turn it on, is for prototypes: the main session writes code itself and the reviewers and browser verifier are skipped. A "harden" pass later runs the careful process area by area before the first deploy with real users or data.

7. **Honest, skimmable reports.** Every change report has a fixed shape: Problem, Result, What changed, Tests, Size, Unverified / risks, Suggestions. The problem is stated in plain words before any technical detail. Agents are told never to fabricate a result, to say what was not checked, and to report bugs or security problems as soon as they find them. Commits, pushes and PRs only happen when I say so.

8. **Smallest change.** Every agent is told to build the smallest change that meets the request, check what already exists first, and name improvements outside the request instead of building them.

## Using it

Copy `CLAUDE.md` and `diagram-cheatsheet.md` to `~/.claude/`, the files in `agents/` to `~/.claude/agents/`, and `templates/` to `~/.claude/templates/`. The rules in `CLAUDE.md` refer to those paths.
