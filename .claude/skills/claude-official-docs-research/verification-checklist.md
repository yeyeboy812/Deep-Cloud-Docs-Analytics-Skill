# Verification Checklist

This checklist is **mandatory** for every finding. Any finding that fails a check MUST be downgraded to `ask_ai_only` or `ambiguous`. Do not skip.

Run through these checks for **every finding** before including it in the report.

- [ ] **Seen in page text?** — Did I read this on an actual docs page (not just Ask AI)?
- [ ] **Wording supported?** — Does the page text actually say this, or am I paraphrasing loosely?
- [ ] **Direct rule vs inference?** — Is this explicitly stated, or am I inferring from context?
- [ ] **Ask AI cross-check** — If this came from Ask AI, is it confirmed by page text? If not, mark `ask_ai_only`.
- [ ] **Ambiguity flagged?** — If the docs are vague or could be read two ways, mark `ambiguous`.
- [ ] **Confidence labeled?** — Does the report entry have a clear status (`confirmed_by_docs` / `ask_ai_only` / `ambiguous`)?
- [ ] **Page recorded?** — Is the source page URL noted for this finding?
- [ ] **No silent resolution?** — If Ask AI and page text conflict, are both versions reported?
- [ ] **Prior claims re-verified?** — If reusing a finding from a previous report, was it re-confirmed in page text this session? If not found, downgrade to `not_currently_confirmed` or `ambiguous`.
- [ ] **Redirects valid?** — Were all 301 redirects between `docs.anthropic.com`, `code.claude.com`, and `platform.claude.com`? Any redirect to another domain is a violation.
- [ ] **No prohibited tools?** — Was WebSearch avoided? Were all fetched URLs on `docs.anthropic.com`, `code.claude.com`, or `platform.claude.com`?
