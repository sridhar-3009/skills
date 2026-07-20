---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

If working from a **local markdown ticket** (`.scratch/…/issues/<NN>-<slug>.md`), update its `**Status:**` field to `resolved` as part of the same commit — so the resolved state and the code land atomically. Blocking edges on other tickets read this field to determine when they can start, so leaving it as `ready-for-agent` after the work is done silently holds up the frontier.

Commit your work to the current branch.
