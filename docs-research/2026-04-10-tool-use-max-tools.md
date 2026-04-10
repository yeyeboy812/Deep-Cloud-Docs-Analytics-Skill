# Docs Research: Tool Use Max Tools Per Request

> _This report follows the skill's implementation pattern. The report format itself is not a documented Claude platform feature._

**Date:** 2026-04-10
**Query:** What is the maximum number of tools allowed in a single Claude API request?
**Scope:** Tool use limits for Claude API — max tools count, any model-specific differences, performance guidance.

**Domain note:** `docs.anthropic.com` now 301-redirects to `platform.claude.com`. All page text below was read from `platform.claude.com` via WebFetch.

## Pages Checked

- [Tool use overview](https://platform.claude.com/docs/en/docs/build-with-claude/tool-use/overview) — relevant (pricing, system prompt tokens)
- [API reference: messages](https://platform.claude.com/docs/en/api/messages) — relevant (tools parameter definition)
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) — relevant (best practices, model guidance)
- [How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works) — checked, no tool count info

## Confirmed Rules (`confirmed_by_docs`)

- **Finding:** The `tools` parameter is an optional array of `ToolUnion`. No explicit maximum count is documented.
  **Source:** https://platform.claude.com/docs/en/api/messages
  **Quote/evidence:** `tools: optional array of ToolUnion` — no size constraint stated.

- **Finding:** Tool definitions consume input tokens. A tool use system prompt is injected automatically (346 tokens for Opus/Sonnet 4.x with `auto`/`none` tool choice).
  **Source:** https://platform.claude.com/docs/en/docs/build-with-claude/tool-use/overview
  **Quote/evidence:** Pricing table lists per-model system prompt token counts. "The `tools` parameter in API requests (tool names, descriptions, and schemas)" listed as token source.

- **Finding:** Best practice is to consolidate related operations into fewer tools to reduce selection ambiguity.
  **Source:** https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
  **Quote/evidence:** "Consolidate related operations into fewer tools. Rather than creating a separate tool for every action… Fewer, more capable tools reduce selection ambiguity."

- **Finding:** Opus handles multiple tools better than Haiku; Haiku may infer missing parameters.
  **Source:** https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
  **Quote/evidence:** "Use the latest Claude Opus (4.6) model for complex tools and ambiguous queries; it handles multiple tools better and seeks clarification when needed. Use Claude Haiku models for straightforward tools, but note they may infer missing parameters."

## Unverified / Conflicting Claims

- **Claim:** Maximum of 128 tools per request.
  **Origin:** Previously reported as `confirmed_by_docs` (prior version of docs).
  **Status:** `ambiguous`
  **Note:** The current tool use overview, API reference, and define-tools pages do NOT state a 128-tool limit. The limit may still exist at the API validation layer but is no longer documented on any page checked. It may have been removed from docs, changed, or moved to a page not yet inspected.

## Constraints & Caveats

- Tool definitions consume input tokens — many tools with long descriptions can hit context limits before any hard count cap.
- `input_examples` add ~20–50 tokens (simple) to ~100–200 tokens (complex) per example.
- The 346-token system prompt overhead applies per-request when at least 1 tool is provided.
- `docs.anthropic.com` now redirects to `platform.claude.com` — skill allowlist needs updating.

## Recommendations

- Design with fewer, consolidated tools rather than many single-purpose ones. — **Based on:** consolidation best practice (`confirmed_by_docs`)
- Use Opus for complex multi-tool scenarios; use Haiku only for straightforward single-tool tasks. — **Based on:** model guidance (`confirmed_by_docs`)
- Keep tool descriptions detailed but concise to manage token overhead. — **Based on:** token cost info (`confirmed_by_docs`)
- _Do not rely on 128 as a hard documented limit — it is no longer stated in current docs._ — **Based on:** 128-tool claim (`ambiguous` — not found in current page text)

## Next Pages to Inspect

- [Tool reference](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference) — may list validation constraints
- API error documentation — may document actual rejection thresholds
- Rate limits / usage limits pages — may mention tool count caps

## Confidence

| Area | Level | Basis |
|---|---|---|
| No explicit max count in current docs | high | Checked 4 pages, none state a limit |
| Token overhead per tool | high | Confirmed in overview pricing section |
| Consolidation best practice | high | Confirmed in define-tools page |
| Opus > Haiku for multi-tool | high | Confirmed in define-tools page |
| 128-tool hard cap | low | Previously documented, now absent from all checked pages |
