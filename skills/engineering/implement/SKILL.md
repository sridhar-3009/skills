---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

Before committing, run a **documentation impact gate**:

1. List durable facts changed by the implementation: observable behaviour, domain language, architecture decisions, or user-facing usage.
2. For each fact, locate the repository's long-lived source of truth — `CONTEXT.md` for engineering/domain knowledge, an ADR for durable decisions, product/user docs for observable behaviour.
3. Either update that source, or record a one-line `N/A: <reason>` beside the fact.
4. If the diff has no durable documentation impact, a single `N/A` note is enough. Do not close out until every durable change is accounted for or marked not applicable.

The delivery spec/issue is the historical artifact; `CONTEXT.md`, ADRs, and product docs carry the long-lived truth.

Commit your work to the current branch.
