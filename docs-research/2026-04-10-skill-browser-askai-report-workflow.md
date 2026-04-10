# Docs Research: Skill with Browser Workflow, Ask AI Discovery, and Report Output

**Date:** 2026-04-10
**Query:** What do official Claude Docs say about building a Claude Code skill that uses docs-site Ask AI as a navigation/discovery layer, verifies findings against docs page text, depends on a browser workflow, and returns a short summary plus a markdown report?
**Scope:** Skills structure/invocation, browser tooling assumptions, Ask AI behavior, report/output practices — official Claude Docs only.

## Pages Checked

- [Skills](https://code.claude.com/docs/en/skills) — relevant (primary)
- [Tools reference](https://code.claude.com/docs/en/tools-reference) — relevant
- [Use Claude Code with Chrome (beta)](https://code.claude.com/docs/en/chrome) — relevant
- [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) — relevant
- [MCP](https://code.claude.com/docs/en/mcp) — checked, no browser-specific MCP documented
- [Commands](https://code.claude.com/docs/en/commands) — checked, no research-specific bundled skills
- [Tool use overview](https://platform.claude.com/docs/en/docs/build-with-claude/tool-use/overview) — checked, API-level only, no Ask AI info

## Confirmed Rules (`confirmed_by_docs`)

### 1. Skills structure and invocation

- **Finding:** Every skill requires a `SKILL.md` file as entrypoint, inside a directory under `.claude/skills/<skill-name>/` (project), `~/.claude/skills/<skill-name>/` (personal), or managed/plugin locations.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Each skill is a directory with `SKILL.md` as the entrypoint."

- **Finding:** Skills support YAML frontmatter with fields: `name`, `description`, `argument-hint`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `model`, `effort`, `context`, `agent`, `hooks`, `paths`, `shell`. All fields are optional; only `description` is recommended.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "All fields are optional. Only `description` is recommended so Claude knows when to use the skill."

- **Finding:** `disable-model-invocation: true` prevents Claude from auto-loading the skill. Only the user can invoke it via `/skill-name`.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Set to `true` to prevent Claude from automatically loading this skill. Use for workflows you want to trigger manually with `/name`."

- **Finding:** `$ARGUMENTS` placeholder in skill content is replaced with user-provided arguments at invocation time. If not present, arguments are appended as `ARGUMENTS: <value>`.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "If `$ARGUMENTS` is not present in the content, arguments are appended as `ARGUMENTS: <value>`."

- **Finding:** Skills can include supporting files (templates, examples, scripts) in the skill directory. Referenced from SKILL.md. Recommended to keep SKILL.md under 500 lines.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Keep `SKILL.md` under 500 lines. Move detailed reference material to separate files."

- **Finding:** Skill content loads once on invocation and stays in context for the session. Auto-compaction re-attaches the first 5,000 tokens of each recently invoked skill within a 25,000-token combined budget.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "the rendered `SKILL.md` content enters the conversation as a single message and stays there for the rest of the session."

- **Finding:** Custom commands have been merged into skills. `.claude/commands/` files still work but skills are recommended.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Custom commands have been merged into skills. A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy` and work the same way."

### 2. Browser tooling

- **Finding:** There is NO built-in "Browser" tool in Claude Code's tool set. Browser capability comes from "Claude in Chrome" — a beta Chrome extension integration, not a core tool.
  **Source:** https://code.claude.com/docs/en/tools-reference
  **Quote/evidence:** The tools reference table lists WebFetch and WebSearch as built-in web tools. No "Browser" tool appears. Chrome integration is documented separately.

- **Finding:** WebFetch is a built-in tool that fetches content from a URL and processes it. It requires permission. It is always available as a core tool.
  **Source:** https://code.claude.com/docs/en/tools-reference
  **Quote/evidence:** Tool table row: "`WebFetch` | Fetches content from a specified URL | Yes"

- **Finding:** WebSearch is a built-in tool that performs web searches. It requires permission. It is always available as a core tool.
  **Source:** https://code.claude.com/docs/en/tools-reference
  **Quote/evidence:** Tool table row: "`WebSearch` | Performs web searches | Yes"

- **Finding:** Chrome integration requires: Chrome/Edge browser, Claude in Chrome extension v1.0.36+, Claude Code v2.0.73+, and a direct Anthropic plan. Must be enabled with `--chrome` flag or `/chrome` command.
  **Source:** https://code.claude.com/docs/en/chrome
  **Quote/evidence:** "Start Claude Code with the `--chrome` flag" and prerequisites section listing all requirements.

- **Finding:** Chrome integration is NOT available through third-party providers (Bedrock, Vertex, Foundry).
  **Source:** https://code.claude.com/docs/en/chrome
  **Quote/evidence:** "Chrome integration is not available through third-party providers like Amazon Bedrock, Google Cloud Vertex AI, or Microsoft Foundry."

- **Finding:** Browser tools from Chrome integration are separate from MCP. No built-in browser MCP server is bundled with Claude Code.
  **Source:** https://code.claude.com/docs/en/chrome + https://code.claude.com/docs/en/mcp
  **Quote/evidence:** Chrome page describes it as an extension integration. MCP page lists registry servers but no built-in browser MCP.

### 3. Report/output practices

- **Finding:** Skills can write files using the Write tool. There is no dedicated "report" tool or report template system in Claude Code.
  **Source:** https://code.claude.com/docs/en/tools-reference
  **Quote/evidence:** Tool table includes `Write` ("Creates or overwrites files") but no report-specific tool.

- **Finding:** Skills support `context: fork` to run in a subagent with its own context window. Results are summarized and returned to the main conversation — this is a documented pattern for producing summaries.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Results are summarized and returned to your main conversation."

## Unverified / Conflicting Claims

- **Claim:** The docs-site "Ask AI" widget can be used as a navigation/discovery aid for finding relevant docs pages.
  **Origin:** Our skill design assumption
  **Status:** `ask_ai_only`
  **Note:** No Claude Docs page documents the "Ask AI" widget's behavior, accuracy, limitations, or intended use. It exists on the docs site but is not documented as a feature in any page checked. Its behavior is entirely undocumented.

- **Claim:** A "Browser" tool exists as a generic built-in tool in Claude Code.
  **Origin:** Our skill's SKILL.md references "Browser" in Tool Constraints section
  **Status:** `ambiguous`
  **Note:** The tools reference lists no "Browser" tool. Browser capability comes from the Chrome extension integration, which exposes its own tools via MCP-like connection. A skill referencing "Browser" as a tool name may be referencing something that doesn't exist as a named tool.

## Constraints & Caveats

- **WebFetch is the reliable fallback, not browser.** WebFetch is a built-in tool always available. Chrome integration is beta, opt-in, and requires specific prerequisites. A skill that "depends on a connected browser workflow" has a fragile dependency.
- **No docs-site Ask AI documentation exists.** Any reliance on Ask AI behavior is based on observation, not documented guarantees.
- **Skill content compaction.** Skills over 5,000 tokens may be truncated after auto-compaction. Complex research workflows that produce long context may lose instructions.
- **WebFetch processes content with a small, fast model.** The tool description states it "Processes the content with the prompt using a small, fast model" — meaning extracted content may be summarized or lossy.
- **Tool availability varies by provider and platform.** The tools reference notes: "Your exact tool set depends on your provider, platform, and settings."
- **`docs.anthropic.com` now redirects to `platform.claude.com` for API docs.** The 301 redirect was observed during this research. Claude Code docs redirect from `docs.anthropic.com` to `code.claude.com`.

## Recommendations

- **Use WebFetch as the primary page-fetching mechanism, not browser.** WebFetch is always available and requires no additional setup. — **Based on:** WebFetch is a built-in tool (confirmed above); Chrome is beta and opt-in (confirmed above)
- **Add browser fallback note to SKILL.md.** The skill already documents WebFetch as fallback, which aligns with docs reality. — **Based on:** No built-in Browser tool exists (confirmed above)
- **Remove "Browser" from Tool Constraints in SKILL.md.** Replace with a note that Chrome extension tools may be used if available, but WebFetch is the required tool. — **Based on:** No "Browser" tool in tools reference (confirmed above)
- **Flag all Ask AI behavior assumptions as undocumented.** No docs page describes Ask AI widget behavior. — **Based on:** Ask AI behavior undocumented (unverified — treat with caution)
- **Keep skill content compact to survive compaction.** SKILL.md should stay under 500 lines, ideally under 5,000 tokens for full re-attachment after compaction. — **Based on:** Compaction re-attaches first 5,000 tokens (confirmed above)
- **Report output is a custom pattern, not a built-in feature.** The "save a markdown report" pattern is our design — there is no built-in report mechanism. This is fine but should be understood as inferred, not documented. — _Based on: no report tool exists (confirmed above) — inferred practice, not documented_

## Next Pages to Inspect

- [Permissions](https://code.claude.com/docs/en/permissions) — to verify tool restriction syntax for allowed-tools
- [Features overview](https://code.claude.com/docs/en/features-overview) — to check for any browser-related feature mentions
- [Context window](https://code.claude.com/docs/en/context-window) — to understand what exactly loads and when

## Confidence

| Area | Level | Basis |
|---|---|---|
| Skills structure and invocation | high | Comprehensive docs page with exact quotes |
| WebFetch as built-in tool | high | Listed in tools reference table |
| WebSearch as built-in tool | high | Listed in tools reference table |
| No built-in "Browser" tool | high | Not in tools reference; Chrome integration is separate |
| Chrome integration requirements | high | Explicit prerequisites documented |
| Ask AI widget behavior | low | Zero documentation found on any page |
| Report/output as built-in feature | low | No report tool or pattern documented — our design |
| Skill compaction behavior | medium | Documented but exact token math may vary |
