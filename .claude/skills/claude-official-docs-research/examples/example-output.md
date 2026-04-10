# Docs Research: Tool Use Max Tools Per Request

> _This report follows the skill's implementation pattern. The report format itself is not a documented Claude platform feature._

**Date:** 2026-04-10
**Query:** What is the maximum number of tools allowed in a single Claude API request?
**Scope:** Tool use limits for Claude API — max tools count, any model-specific differences.

## Pages Checked

- [Tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview) — relevant
- [API reference: messages](https://docs.anthropic.com/en/api/messages) — relevant
- [Model comparison](https://docs.anthropic.com/en/docs/about-claude/models) — checked, no tool limit info

## Confirmed Rules (`confirmed_by_docs`)

- **Finding:** Up to 128 tools can be defined in a single API request.
  **Source:** https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview
  **Quote/evidence:** "You can define up to 128 tools in a single request."

- **Finding:** Large numbers of tools may increase latency and reduce accuracy.
  **Source:** https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview
  **Quote/evidence:** Performance guidance section recommends keeping tool count reasonable.

## Unverified / Conflicting Claims

- **Claim:** Opus handles more tools with less accuracy degradation than Haiku.
  **Origin:** Ask AI
  **Status:** `ask_ai_only`
  **Note:** Ask AI stated this but no docs page confirms model-specific tool count behavior.

## Constraints & Caveats

- Tool definitions consume input tokens — many tools with long descriptions can hit context limits.
- The 128 limit is per-request, not per-conversation.

## Recommendations

- Stay well under 128 tools in practice; aim for <20 for reliable routing. — **Based on:** 128 tool limit (confirmed above)
- If using many tools, keep descriptions short to save tokens. — **Based on:** performance guidance (confirmed above)
- Test accuracy with target tool count before shipping. — **Based on:** performance guidance (confirmed above); model-specific behavior (`ask_ai_only` — treat with caution)

## Next Pages to Inspect

- Token counting docs (to estimate tool definition overhead)
- Rate limits page (to check if tool count affects rate limits)

## Confidence

| Area | Level | Basis |
|---|---|---|
| Max tool count (128) | high | Confirmed in page text |
| Performance impact | medium | General guidance in docs, no hard numbers |
| Model-specific behavior | low | Ask AI only, no page confirmation |
