---
name: claude-official-docs-research
description: Research and verify information from official Claude Docs surfaces (docs.anthropic.com, code.claude.com, platform.claude.com). Verifies all findings against actual docs page text. Ask AI is an optional, undocumented navigation aid only. Returns a short chat answer and saves a full markdown report.
argument-hint: "<focused research question about Claude capabilities, limits, or API behavior>"
disable-model-invocation: true
---

# Claude Official Docs Research

## Purpose

Receive a focused research question about Claude (capabilities, limits, API, skills, etc.) and answer it using **only** official Claude Docs surfaces (`docs.anthropic.com`, `code.claude.com`, `platform.claude.com`). Return verified findings with clear confidence labels.

## Allowed Sources

- `docs.anthropic.com` page text — **primary and authoritative**
- `code.claude.com` page text — **primary and authoritative** (Claude Code docs)
- `platform.claude.com` page text — **primary and authoritative** (current redirect target for docs.anthropic.com)
- Ask AI on docs site — **undocumented observation-based navigation aid only, never final truth**
- No other websites, no web search, no third-party sources
- Official 301 redirects between the three domains above are expected and valid.

See [source-policy.md](source-policy.md) for full rules.

## Tool Constraints

- **WebFetch**: primary retrieval tool. Allowed ONLY for `docs.anthropic.com`, `code.claude.com`, and `platform.claude.com` URLs.
- **WebSearch**: PROHIBITED. Do not use. No broad web search under any circumstances.
- **Browser** (if available): optional, observational only — may be used to view the allowed domains above, but WebFetch is the required fallback and default.
- If a URL outside these three domains appears in any context, do NOT fetch or open it.
- If WebFetch encounters a 301 redirect between allowed domains, follow it and treat the redirected page as a valid docs source.

## Operating Flow

1. **Parse request** — reduce `$ARGUMENTS` to a tight, specific research question.
2. **Fetch docs pages** via WebFetch (`docs.anthropic.com`, `code.claude.com`, or `platform.claude.com`).
   - Follow any 301 redirects between these official domains — redirected pages are valid sources.
   - Browser may be used if available, but WebFetch is the default and required method.
3. **(Optional, undocumented) Use Ask AI** — the docs-site chat widget can help discover candidate pages and terms, but it is an observation-based navigation aid, not a documented Claude platform feature. Its responses are never authoritative.
   - Use the prompt structure in [ask-ai-prompt-template.md](ask-ai-prompt-template.md).
4. **Record Ask AI response** (if used) — save suggested pages/terms verbatim for the report audit trail.
5. **Open each candidate page** — read the actual page text via WebFetch (or browser if available).
6. **Verify findings** against the [verification-checklist.md](verification-checklist.md).
7. **Classify every finding** as one of:
   | Status | Meaning |
   |---|---|
   | `confirmed_by_docs` | Found in page text with direct support **in this session** |
   | `ask_ai_only` | Returned by Ask AI but not confirmed in any page | 
   | `ambiguous` | Partial support, unclear wording, or conflicting info |
   | `not_currently_confirmed` | Previously reported as confirmed but not found in current checked pages |
8. **Output**:
   - **Chat**: short answer (3-8 lines) with key findings and confidence.
   - **Report**: full markdown report saved to project using [output-template.md](output-template.md).

## Classification Rules

- If a finding appears only in Ask AI and not in page text: mark `ask_ai_only`.
- If page text is ambiguous or partially supports the claim: mark `ambiguous`.
- A finding can ONLY be classified as `confirmed_by_docs` if the exact claim is directly supported by page text you have read in this session.
- If a claim was previously `confirmed_by_docs` but is absent from current checked pages, downgrade it to `not_currently_confirmed` or `ambiguous`. Never carry forward a prior confirmation without re-verifying.
- Never silently upgrade `ask_ai_only` to confirmed.
- Unknown stays unknown. Do not invent answers.

## Fail-Closed Principle

If information cannot be verified from docs page text, say so explicitly. An honest "not confirmed in docs" is always preferred over a guess.

## Report Location

> **Note:** Saving a markdown report is this skill's implementation pattern for traceability, not a documented Claude platform feature.

Save reports to: `docs-research/YYYY-MM-DD-<slug>.md`

## Invocation

This skill is **manual-only**. Invoke with:
```
/claude-official-docs-research <your focused question>
```
