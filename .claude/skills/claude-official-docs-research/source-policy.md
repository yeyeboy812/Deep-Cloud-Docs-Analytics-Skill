# Source Policy

## Allowed Sources

| Source | Role | Trust Level |
|---|---|---|
| `docs.anthropic.com` page text | Primary authority | **Authoritative** |
| `code.claude.com` page text | Primary authority (Claude Code docs) | **Authoritative** |
| `platform.claude.com` page text | Primary authority (current redirect target) | **Authoritative** |
| Ask AI (docs site widget) | Discovery/navigation aid (undocumented, observation-based) | **Not authoritative** |

> **Note:** Official Claude Docs surfaces redirect between `docs.anthropic.com`, `code.claude.com`, and `platform.claude.com` via 301. All three are official Anthropic documentation. Follow redirects between them; treat redirected pages as valid sources.

## Prohibited Sources

- Broad web search engines
- Third-party blogs, forums, Stack Overflow
- OpenAI, Gemini, or other AI provider docs
- Cached/scraped docs mirrors
- Any domain other than `docs.anthropic.com`, `code.claude.com`, and `platform.claude.com`

## Tool Restrictions

- `WebFetch` — primary retrieval tool. Only for `docs.anthropic.com`, `code.claude.com`, and `platform.claude.com` URLs. Follow 301 redirects between these domains. Block all other domains.
- `WebSearch` — never use. Prohibited entirely within this skill.
- `Browser` (if available) — optional, observational. Only for the three allowed domains. WebFetch is always the required default.

## Rules

1. **Page text is truth.** If a docs page says X, that is the finding.
2. **Ask AI is a compass, not a map.** Use it to find pages and terms. Never cite it as confirmation. Ask AI claims cannot be the sole basis for any recommendation in the report.
3. **Conflicts must be labeled.** If Ask AI says X but page text says Y (or says nothing), report both with clear labels. Do not silently pick one.
4. **Unknowns stay unknown.** If docs don't address the question, the answer is "not documented" — not a guess.
5. **No synthesis across non-Anthropic sources.** Do not combine docs findings with outside knowledge to produce a conclusion the docs alone don't support.
6. **Version awareness.** Note if a docs page appears outdated or references a specific API version. Flag it.
