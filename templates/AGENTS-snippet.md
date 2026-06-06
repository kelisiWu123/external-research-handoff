## External research handoff rule

When a task depends on external, current, version-specific, or niche information that cannot be verified from this repository, do not guess and do not proceed directly to implementation.

Examples include SDK/API support, permissions, signing, ACL, platform capabilities, official documentation, changelogs, GitHub/GitCode issues, community examples, product/tool comparisons, licensing, pricing, or security policy.

If Codex detects this situation by itself, ask the user whether to generate a Markdown research handoff prompt that they can paste into a search-capable platform such as GPT, Grok, Perplexity, Gemini, or another web-enabled assistant.

If the user says `外查`, do not ask for confirmation. Treat it as an explicit request to externalize the current blocker. Directly generate the Markdown research handoff prompt.

The handoff prompt must clearly separate:

- local facts already verified
- unverified assumptions
- what has already been tried
- exact questions that require external confirmation
- expected Markdown output from the external platform
- a Codex-ready instruction Markdown section that can be pasted back directly

The handoff prompt must require the external platform to return Markdown containing:

- conclusion summary
- source list with links and credibility judgment
- feasibility judgment
- version constraints
- permissions/configuration/environment requirements
- risks
- recommended solution
- Codex-ready instruction Markdown that can be pasted back into Codex directly
- Codex execution plan
- validation plan
- fallback plan

When the user pastes the returned research back, treat it as research input, not final truth. Compare it with the local repository before editing code.

The returned Markdown must be actionable without rewriting. It should tell Codex what to inspect, what files may need changes, what commands to run, how to validate success, and what fallback to use if the main path fails.
