# Trust log

Precedents and rule-based actions for this repository (kitchen trust skill).

## 2026-12-10 · Plane tracking for audit findings
- Case: the audit found a language-switch bug and three plans that contradict the code; the repo had no `AGENTS.md` naming its Plane project, so findings went to the decisions thread.
- Proposal: audit agent recommended excluding the repo from drift and mutation checks; alternative offered: track it in Plane.
- Decision: Daniel, "Plane-Projekt anlegen"; T3 thread "Audit-Entscheidungen", audit item 29.
- Scope: this PR (AGENTS.md with the Plane block, CLAUDE.md) and tickets ALCOHOL-1, ALCOHOL-2.
- Rule: none.
- Link: ALCOHOL-1, ALCOHOL-2.

## 2026-12-10 · Merging #5
- Case: docs-only PR (Plane block, trust log, no CI in this repo, so merge gate G5 needs Daniel's explicit OK).
- Proposal: audit agent asked to merge.
- Decision: Daniel, "Ja, beide mergen"; T3 thread "Audit-Entscheidungen".
- Scope: this PR (and its sibling docs PR in the other repo).
- Rule: none.
- Link: https://github.com/dasomji/alcohol-calculator/pull/5
