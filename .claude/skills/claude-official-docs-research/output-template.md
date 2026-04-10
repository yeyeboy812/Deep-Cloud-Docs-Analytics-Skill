# Output Template

> **Note:** This report format is a skill implementation pattern for traceability, not a documented Claude platform feature.

Use this structure for full research reports.

---

```markdown
# Docs Research: [Short Title]

**Date:** YYYY-MM-DD
**Query:** [Original research question]
**Scope:** [What was investigated, boundaries]

## Pages Checked

- [Page title](URL) — relevant / not relevant
- ...

## Confirmed Rules (`confirmed_by_docs`)

- **Finding:** [statement]
  **Source:** [page URL]
  **Quote/evidence:** [brief excerpt or paraphrase]

## Unverified / Conflicting Claims

- **Claim:** [statement]
  **Origin:** Ask AI / ambiguous page text
  **Status:** `ask_ai_only` | `ambiguous` | `not_currently_confirmed`
  **Note:** [why unverified, what's missing]

## Constraints & Caveats

- [Any limits, version dependencies, or edge cases]

## Recommendations

- [Actionable item] — **Based on:** [cite which `confirmed_by_docs` finding] _(docs-confirmed)_
- [Actionable item] — **Based on:** [inference from docs state] _(implementation inference)_
- _Flag any recommendation based on `ask_ai_only`, `ambiguous`, or `not_currently_confirmed` findings._

## Next Pages to Inspect

- [Pages that may have more info but weren't checked yet]

## Confidence

| Area | Level | Basis |
|---|---|---|
| [sub-topic] | high / medium / low | [why] |
```
