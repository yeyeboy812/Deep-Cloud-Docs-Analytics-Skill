# Ask AI Prompt Template

> **Status:** Ask AI is an undocumented, observation-based navigation aid on the docs site. It is not a documented Claude platform feature. Use it only for page/term discovery, never as a source of truth.

Use this structure when querying Ask AI on the Claude Docs site. Adapt the `[TOPIC]` and `[SPECIFICS]` to the current research question.

---

## Template

```
I need to find specific documentation about [TOPIC].

Please point me to:
1. Exact page names/URLs that cover [SPECIFICS]
2. Key terms or parameter names I should search for
3. Any documented limits, constraints, or requirements related to this
4. Related sections that might contain edge cases or caveats
5. Anything that has changed recently regarding [TOPIC]

Be specific — page names and exact terms only, not general explanations.
```

---

## Usage Rules

- Fill in `[TOPIC]` with the narrow subject (e.g., "tool use token limits", "vision input formats").
- Fill in `[SPECIFICS]` with the exact aspect you need (e.g., "maximum number of tools per request").
- Do NOT ask Ask AI to "explain everything about X".
- Do NOT treat the response as verified — it is a lead, not a source.
- Record which pages/terms Ask AI suggests, then go verify each one.
