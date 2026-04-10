# Docs Research: Claude Code Skill Structure for Docs Research with Ask AI Navigation

**Date:** 2026-04-10
**Query:** Find official Claude Docs information relevant to building a Claude Code skill that uses the docs-site Ask AI only as a navigation layer, verifies claims against docs page text, and returns a short summary plus a markdown report.
**Scope:** Skill file structure, frontmatter fields, invocation control, supporting files, output patterns.

## Pages Checked

- [Skills](https://code.claude.com/docs/en/skills) — relevant (primary source)
- [Custom slash commands](https://code.claude.com/docs/en/custom-slash-commands) — 404, merged into skills page

## Confirmed Rules (`confirmed_by_docs`)

- **Finding:** Every skill needs a `SKILL.md` file as the entrypoint. Other files in the directory are optional supporting files.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Each skill is a directory with `SKILL.md` as the entrypoint"

- **Finding:** `disable-model-invocation: true` prevents Claude from automatically loading/invoking the skill. User must invoke manually with `/name`.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Set to `true` to prevent Claude from automatically loading this skill. Use for workflows you want to trigger manually with `/name`. Default: `false`."

- **Finding:** Project-level skills live at `.claude/skills/<skill-name>/SKILL.md`.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** Location table shows `.claude/skills/<skill-name>/SKILL.md` for "This project only".

- **Finding:** Supporting files (templates, examples, scripts) are supported in the skill directory.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** Shows directory structure with SKILL.md, template.md, examples/, scripts/ as valid supporting files.

- **Finding:** The `argument-hint` field shows a hint during autocomplete for expected arguments.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Hint shown during autocomplete to indicate expected arguments."

- **Finding:** Skill description should be under 250 characters (truncated in listing). Front-load the key use case.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "descriptions longer than 250 characters are truncated in the skill listing"

- **Finding:** `$ARGUMENTS` placeholder is replaced with user-supplied arguments. If not present, appended as `ARGUMENTS: <value>`.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "If `$ARGUMENTS` is not present in the content, arguments are appended as `ARGUMENTS: <value>`."

- **Finding:** Custom commands (`.claude/commands/`) are now merged into skills. Skills take precedence if both share a name.
  **Source:** https://code.claude.com/docs/en/skills
  **Quote/evidence:** "Custom commands have been merged into skills... if a skill and a command share the same name, the skill takes precedence."

- **Finding:** Claude Code docs have moved from `docs.anthropic.com/en/docs/claude-code/*` to `code.claude.com/docs/en/*` (301 redirect).
  **Source:** Direct observation — 301 Moved Permanently redirect.
  **Quote/evidence:** Redirect from `docs.anthropic.com/en/docs/claude-code/skills` to `code.claude.com/docs/en/skills`.

## Unverified / Conflicting Claims

- **Claim:** Ask AI on docs.anthropic.com can return specific page names and structured answers when prompted with targeted questions.
  **Origin:** Assumption from skill design
  **Status:** `ambiguous`
  **Note:** No docs page describes Ask AI's capabilities or behavior. This is based on expected behavior of the docs-site widget, not documented guarantees.

## Constraints & Caveats

- Description truncation at 250 chars doesn't affect our skill since `disable-model-invocation: true` means the description is never loaded into Claude's context.
- Skill content loads once when invoked and stays in conversation. Auto-compaction keeps first 5,000 tokens.
- SKILL.md should stay under 500 lines per docs recommendation.
- The `name` field must be lowercase letters, numbers, and hyphens only (max 64 chars). Our name `claude-official-docs-research` is valid (31 chars).

## Recommendations

- Keep SKILL.md compact — it loads into conversation context and counts against the 5,000-token compaction budget.
- Use `$ARGUMENTS` in SKILL.md so the research question flows in cleanly.
- Source policy must cover both `docs.anthropic.com` and `code.claude.com` (done).
- Consider adding `allowed-tools` for WebFetch to pre-approve docs fetching without prompts.

## Next Pages to Inspect

- [Memory](https://code.claude.com/docs/en/memory) — for CLAUDE.md interaction patterns
- [Hooks](https://code.claude.com/docs/en/hooks) — if we want to enforce source restrictions programmatically
- [Permissions](https://code.claude.com/docs/en/permissions) — for tool restriction patterns

## Confidence

| Area | Level | Basis |
|---|---|---|
| Skill file structure | high | Confirmed in page text with examples |
| disable-model-invocation behavior | high | Explicitly documented with behavior table |
| Supporting files pattern | high | Confirmed with directory structure example |
| Ask AI widget behavior | low | Not documented, assumed from widget experience |
| Domain redirect permanence | medium | Observed 301, but redirect policies can change |
