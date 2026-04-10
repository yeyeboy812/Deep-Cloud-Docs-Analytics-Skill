# Docs Research: Tool Count Limits, Token Overhead & Many-Tool Best Practices

> _This report follows the skill's implementation pattern. The report format itself is not a documented Claude platform feature._

**Date:** 2026-04-10
**Query:** Find official Claude Docs information about tool count limits, token overhead of tool definitions, and best practices for many-tool setups in Claude.
**Scope:** Tool count caps, token costs of tool definitions, performance degradation thresholds, scaling strategies (tool search, defer_loading), model-specific behavior.

**Domain note:** `docs.anthropic.com` 301-redirects to `platform.claude.com`. All page text read from `platform.claude.com` via WebFetch. Valid per skill policy.

## Pages Checked

- [Tool use overview](https://platform.claude.com/docs/en/docs/build-with-claude/tool-use/overview) — relevant (pricing, system prompt tokens)
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) — relevant (best practices, model guidance, input_examples costs)
- [Tool reference](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference) — relevant (defer_loading, tool properties)
- [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) — relevant (10k limit, accuracy threshold, scaling strategy)

## Confirmed Rules (`confirmed_by_docs`)

- **Finding:** Maximum 10,000 tools in a tool catalog (with tool search).
  **Source:** tool search tool page, "Limits" section
  **Quote:** "Maximum tools: 10,000 tools in your catalog"

- **Finding:** Tool selection accuracy degrades significantly beyond 30–50 tools without tool search.
  **Source:** tool search tool page, intro
  **Quote:** "Claude's ability to correctly pick the right tool degrades significantly once you exceed 30–50 available tools."

- **Finding:** A typical multi-server setup consumes ~55k tokens in tool definitions alone.
  **Source:** tool search tool page, intro
  **Quote:** "A typical multi-server setup (GitHub, Slack, Sentry, Grafana, Splunk) can consume ~55k tokens in definitions before Claude does any actual work."

- **Finding:** Tool search reduces definition token overhead by 85%+, loading only 3–5 tools per search.
  **Source:** tool search tool page, intro
  **Quote:** "Tool search typically reduces this by over 85%, loading only the 3–5 tools Claude actually needs for a given request."

- **Finding:** System prompt overhead is 346 tokens (auto/none) or 313 tokens (any/tool) for Claude 4.x models when ≥1 tool is provided. 0 tokens if no tools provided.
  **Source:** overview page, pricing table
  **Quote:** Table listing per-model system prompt token counts.

- **Finding:** Token sources for tool use: `tools` parameter (names, descriptions, schemas), `tool_use` blocks, `tool_result` blocks.
  **Source:** overview page, pricing section
  **Quote:** Listed as "additional tokens from tool use."

- **Finding:** `input_examples` add ~20–50 tokens (simple) to ~100–200 tokens (complex nested objects).
  **Source:** define-tools page, "Requirements and limitations"
  **Quote:** "Token cost — Examples add to prompt tokens: ~20-50 tokens for simple examples, ~100-200 tokens for complex nested objects"

- **Finding:** Best practice: consolidate related operations into fewer tools with an `action` parameter.
  **Source:** define-tools page, best practices
  **Quote:** "Consolidate related operations into fewer tools. Rather than creating a separate tool for every action (create_pr, review_pr, merge_pr), group them into a single tool with an action parameter. Fewer, more capable tools reduce selection ambiguity."

- **Finding:** Best practice: aim for 3–4 sentences per tool description, more for complex tools.
  **Source:** define-tools page, best practices
  **Quote:** "Aim for at least 3-4 sentences per tool description, more if the tool is complex."

- **Finding:** Opus handles multiple tools better and seeks clarification; Haiku may infer missing parameters.
  **Source:** define-tools page, "Choosing a model"
  **Quote:** "Use the latest Claude Opus (4.6) model for complex tools and ambiguous queries; it handles multiple tools better and seeks clarification when needed. Use Claude Haiku models for straightforward tools, but note they may infer missing parameters."

- **Finding:** `defer_loading: true` excludes tools from system prompt; tools load on-demand via tool search. Preserves prompt cache.
  **Source:** tool reference page + tool search page
  **Quote:** "Tools with defer_loading: true are stripped from the rendered tools section before the cache key is computed."

- **Finding:** Keep 3–5 most frequently used tools non-deferred.
  **Source:** tool search page, optimization tips
  **Quote:** "Keep 3-5 most frequently used tools as non-deferred"

- **Finding:** Tool search model support: Sonnet 4.0+, Opus 4.0+ only. No Haiku.
  **Source:** tool search page, limits
  **Quote:** "Model support: Claude Mythos Preview, Sonnet 4.0+, Opus 4.0+ only (no Haiku)"

- **Finding:** Use tool search when you have 10+ tools or >10k tokens in definitions.
  **Source:** tool search page, "When to use"
  **Quote:** "Good use cases: 10+ tools available in your system; Tool definitions consuming >10k tokens"

## Unverified / Conflicting Claims

- **Claim:** Maximum of 128 tools per request (without tool search).
  **Origin:** Previously reported as confirmed from older docs.
  **Status:** `not_currently_confirmed`
  **Note:** No checked page states a 128-tool limit. The tool search page documents 10,000 as the catalog max. The old 128 cap may have been removed, raised, or moved. Not found in current page text.

## Constraints & Caveats

- The 10,000 limit applies to the tool catalog when using tool search. Without tool search, no explicit max is documented, but accuracy degrades past 30–50.
- Tool definitions consume input tokens proportional to name + description + schema complexity. No per-tool token formula is documented.
- `defer_loading` requires at least one non-deferred tool in the request (400 error otherwise).
- Tool search is not compatible with `input_examples`.
- The 30–50 accuracy threshold is qualitative ("degrades significantly"), not a hard cutoff.

## Recommendations

- For <10 tools: use standard tool calling, keep descriptions detailed. — **Based on:** tool search "when to use" guidance _(docs-confirmed)_
- For 10–50 tools: consolidate aggressively, use Opus, consider tool search. — **Based on:** 30–50 accuracy threshold + consolidation best practice _(docs-confirmed)_
- For 50+ tools: use tool search with `defer_loading`, keep 3–5 core tools non-deferred. — **Based on:** tool search docs _(docs-confirmed)_
- Budget ~55k tokens for a 5-service tool setup without deferral; expect ~85% reduction with tool search. — **Based on:** token overhead figures _(docs-confirmed)_
- Do not rely on 128 as a hard cap — it is absent from current docs. — **Based on:** absence from all checked pages _(implementation inference — treat with caution)_
- Use Opus for complex multi-tool scenarios; avoid Haiku for tool search entirely (unsupported). — **Based on:** model support limits _(docs-confirmed)_

## Next Pages to Inspect

- [Server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools) — may have additional server-tool-specific limits
- [Tool use with prompt caching](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-use-with-prompt-caching) — caching interaction with large tool sets
- API rate limits page — may mention tool-count-specific rate limits

## Confidence

| Area | Level | Basis |
|---|---|---|
| 10,000 tool catalog max (with tool search) | high | Explicit in tool search page |
| 30–50 accuracy degradation threshold | high | Explicit in tool search page |
| System prompt token overhead (346/313) | high | Table in overview page |
| ~55k tokens for 5-service setup | high | Explicit in tool search page |
| 85%+ reduction via tool search | high | Explicit in tool search page |
| Consolidation best practice | high | Explicit in define-tools page |
| Opus > Haiku for multi-tool | high | Explicit in define-tools page |
| defer_loading preserves cache | high | Explicit in tool reference page |
| Old 128-tool cap | low | Not found in any current page |
