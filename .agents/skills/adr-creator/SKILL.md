---
name: adr-creator
description: Create or supersede Architecture Decision Records for important dev-wiki technical decisions. Use when a decision affects multiple implementations, establishes a lasting constraint, or needs its alternatives and consequences recorded; do not use for routine implementation details.
---

# Create a dev-wiki ADR

Record a durable technical decision in `docs/adr` without rewriting the history of previously accepted decisions.

## Before writing

1. Read `AGENTS.md`, `docs/adr/README.md`, `docs/adr/template.md`, and the existing ADRs related to the decision.
2. Read the relevant requirements and implementation. Describe the repository as it exists; do not invent constraints or alternatives.
3. Confirm that the subject warrants an ADR. Use ordinary code or PR documentation when the choice is local, easily reversible, or has no lasting architectural effect.
4. If the decision is not yet made, create a `Proposed` ADR. Ask the user only when a missing choice would materially change the decision.

## Create the record

- Choose the next unused four-digit number. Never reuse or renumber an existing ADR.
- Name the file `<number>-<english-kebab-case-title>.md`.
- Follow `docs/adr/template.md`; remove all placeholder text from the completed record.
- Write the ADR in Japanese. Keep technology names and identifiers in their canonical form.
- Set `Date` to the decision date in `YYYY-MM-DD` format. Do not backdate a retrospective record unless the original decision date is supported by repository evidence.
- Explain the concrete context, decision drivers, credible alternatives, selected decision, positive and negative consequences, and actionable follow-up.
- Give the selected option the same level of scrutiny as the rejected options. Do not turn the ADR into a promotional document.
- Link to requirements or other ADRs when the relationship helps a future reader understand the decision.

## Preserve decision history

- Do not change the decision or tradeoffs of an `Accepted` ADR in place.
- For a changed decision, create a new ADR with status `Accepted` or `Proposed`, mark the old ADR `Superseded`, and add reciprocal links.
- Use `Deprecated` only when the decision should no longer be followed and there is no direct replacement.
- Meaning-preserving corrections such as typos, broken links, and clarifications may update the existing ADR.

## Finish

1. Add or update the entry in `docs/adr/README.md` in numeric order.
2. Check that every relative link resolves and that the record contains no template placeholders.
3. Run the repository formatter and relevant checks.
4. Do not commit, push, open a pull request, or change ADR status beyond the user's request.
