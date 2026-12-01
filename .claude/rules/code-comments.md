# Code comments

The code is the only source of truth for WHAT it does and HOW.
Comments exist only for what the code cannot express.

## Write a comment only for

- WHY: the reason behind a non-obvious choice, and the alternative that was rejected (and why).
- External constraints: business rules, client requirements, legal/regulatory rules, quirks of external APIs, bugs in dependencies (link the issue).
- Invariants and assumptions not enforced by types or tests (e.g. "caller already holds the lock", "input is sorted by date").
- Traps: code that looks wrong or removable but is not ("do not await here: ...").
- References: ticket, ADR, issue, spec.

## Never write

- Comments that restate the code (`// fetch user`, `// loop over items`).
- Docstrings that narrate the implementation or repeat names/types already in the signature.
- Commented-out code, changelog comments ("added by", "fixed on"), section banners.
- TODOs without an owner or ticket.

## Before adding a comment

Try first: a better name, extracting a function, a stricter type, a test.
Comment only if the information still cannot live in the code.

## When reading code

Never trust a comment about behavior: read the implementation.
If a comment contradicts the code, the code wins. Flag the mismatch, then fix or delete the comment.

## When changing code

Update or delete every comment affected by the change in the same edit. A stale comment is a bug.
When cleaning up, remove WHAT comments and keep WHY comments.

## Fixing existing comments you come across

While working on a task, bring the comments in the files you touch in line with these rules, in the same change:

- WHAT/HOW comments: read the code to confirm what it does, then delete the comment. If the code is unclear without it, improve names or structure instead.
- Explanations that are not about one line of code (how a flow or subsystem works, architecture, procedures, background): move them to the documentation (`README.md` for user-facing behavior, `docs/` or `CONTRIBUTING.md` for maintainers) by updating the page that covers that area, then delete the comment. If no page fits, add the content to the closest one and say so in your report. Do not leave the explanation in the code.
- Old comments (written before your change): review each one against the current code. Fix claims that are wrong, delete the ones that are stale or restate the code, keep and tighten genuine WHY, constraint, invariant and trap comments.
- Stay within the files and areas your task touches: no repo-wide comment sweeps unless asked. List the comment cleanups in your summary and in the commit/PR description, so reviewers can tell them apart from the functional change.

## Exception: public contracts

Docs on exported APIs (TSDoc/JSDoc, OpenAPI, plugin/MCP tool descriptions) are allowed.
They describe the contract (inputs, outputs, errors, side effects), never the implementation.

Comments are written in English.
