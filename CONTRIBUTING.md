# Contributing

New templates, better examples and fixes are welcome. The goal of this repo is a small set of practical, tool-neutral markdown templates that teams running AI-DLC with coding agents can copy and use the same day.

## Ideas we'd love

- **New templates** for work these don't cover yet, for example: incident review for agent-written code, bug report an agent can fix from, design handoff, data/analytics spec, migration plan, security review, onboarding a new agent to a repo.
- **New worked examples** in `examples/`, ideally from a different domain (B2B SaaS, mobile, data pipelines, internal tools).
- **Agent setup snippets** for other coding agents (Windsurf, GitHub Copilot, Kiro, opencode and others).
- **Translations.**
- **Fixes**: unclear guidance, a common mistake we missed, a broken link.

Not sure if something fits? Open a [Discussion](https://github.com/OrgSignals/ai-dlc-templates/discussions) first.

## How to add a template

1. Put it in `templates/` with a short, lower-case, hyphenated name (`incident-review.md`).
2. Follow the same three-part shape as the others:
   - **When to use this**: one paragraph. When, who, and what goes wrong without it.
   - **Template**: in a ` ```markdown ` block so it copies cleanly, with short inline guidance in `<!-- comments -->`.
   - **Common mistakes**: exactly three, each with a one-line fix.
3. Add a row to the table in `README.md` and, if it belongs to a phase, to `stage-map/ai-dlc-stage-map.md`.
4. If you can, add a filled-in version to an example in `examples/`.

## Style

- Plain language. Short sentences. Write for a busy PM, engineer or QA, not for a methodology textbook.
- Tool-neutral: if a template mentions a specific agent, show the equivalent for the others.
- No product pitches, tracking links or vendor-specific requirements. Templates must be usable with no account anywhere.
- Fictional examples only: no real customer data, company names or people.

## Pull requests

- One template or example per PR where possible.
- Explain in the PR description what problem the change solves and who it's for.
- By contributing, you agree your contribution is licensed under the repo's [MIT License](LICENSE).

## Code of conduct

Be kind, assume good intent, and keep feedback about the work.
