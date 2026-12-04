# AI-DLC templates: PRD, decision record, spec and review templates for teams using AI coding agents

**AI-DLC templates** is a free, MIT-licensed set of markdown templates for running the AI-Driven Development Lifecycle (AI-DLC) as a team. It is for product managers, designers, engineers and QA who build software with coding agents such as **Claude Code**, **Cursor** or **OpenAI Codex**, and who need the intent, decisions, specs and reviews around that code to stay written down and current. The templates follow the open [AI-DLC methodology](https://github.com/awslabs/aidlc-workflows) published by AWS Labs: a human-approved loop through Initialization, Ideation, Inception, Construction and Operation. They are plain markdown, work in any repo or wiki, and need no account or tool. The SignalsAI team has built its entire product this way for the past six months, using adapted versions of these templates.

## What's inside

| Template | What it's for | Who fills it | When |
| --- | --- | --- | --- |
| [living-prd.md](templates/living-prd.md) | A PRD that stays current: intent, users, scope, success measures, decisions log, open questions, change history | Product manager, with design and engineering | Ideation; updated through Operation |
| [decision-record.md](templates/decision-record.md) | One decision: context, options, decision, owner, date, reason, linked requirement and PR, rules an agent can check | Whoever owns the decision | Any time a choice would surprise a future reader |
| [technical-spec.md](templates/technical-spec.md) | A spec an agent can build from: constraints, interfaces, numbered acceptance criteria, out of scope | Engineering lead | Inception, before code |
| [approval-gate-checklist.md](templates/approval-gate-checklist.md) | What a human checks at each gate: plan, spec, PR, release | The named approver for that gate | End of Ideation, Inception, each PR, before release |
| [agent-handoff.md](templates/agent-handoff.md) | The context package a developer gives their coding agent: goal, what to read, boundaries, commands, when to stop and ask | Developer | Start of each Construction task |
| [pr-intent-review.md](templates/pr-intent-review.md) | Reviewing an AI-written PR against the approved spec and decisions, not just for code quality | Reviewer (optionally pre-filled by a review agent) | Every agent-written PR |
| [test-plan-from-spec.md](templates/test-plan-from-spec.md) | QA test cases derived from acceptance criteria, with a coverage map and decision checks | QA | Inception, in parallel with Construction |
| [release-feedback.md](templates/release-feedback.md) | What shipped, results against success measures, what users said, what goes into the next intent | Product manager, with engineering and support | 1–4 weeks after release |

Also in this repo:

- **[Stage map](stage-map/ai-dlc-stage-map.md)**: the five AI-DLC phases and which template helps in each.
- **[Example: checkout recovery](examples/checkout-recovery/)**: a filled-in PRD, decision record and spec for one e-commerce feature (email first, stop after purchase, no discounts in v1).

## How to use with your coding agent

Copy `templates/` into your repo (for example as `docs/templates/`), keep your filled-in documents next to it (`docs/prd/`, `docs/specs/`, `docs/decisions/`), then tell your agent where they are.

**Claude Code** — add to `CLAUDE.md` in the repo root:

```markdown
Before writing code, read the spec in docs/specs/ and any decision in docs/decisions/ it links.
When asked for a PRD, spec, decision, test plan or PR review, start from the matching file in docs/templates/.
Never contradict an accepted decision record; if the code needs to, stop and ask.
```

**Cursor** — create `.cursor/rules/ai-dlc.mdc`:

```markdown
---
description: Follow AI-DLC specs, decisions and templates
alwaysApply: true
---
Before writing code, read the spec in docs/specs/ and any decision in docs/decisions/ it links.
When asked for a PRD, spec, decision, test plan or PR review, start from the matching file in docs/templates/.
Never contradict an accepted decision record; if the code needs to, stop and ask.
```

**Codex (and other agents that read `AGENTS.md`)** — add to `AGENTS.md` in the repo root:

```markdown
Before writing code, read the spec in docs/specs/ and any decision in docs/decisions/ it links.
When asked for a PRD, spec, decision, test plan or PR review, start from the matching file in docs/templates/.
Never contradict an accepted decision record; if the code needs to, stop and ask.
```

Then, for each task, paste a filled-in [agent-handoff.md](templates/agent-handoff.md) as the first message of the session. For reviews, you can ask a second agent to fill in [pr-intent-review.md](templates/pr-intent-review.md) against the spec, and have a person make the final call.

## Tips

- **Write the out-of-scope list first.** Agents fill gaps with plausible features; a named list of what you are not building is the cheapest guard you have.
- **Make decisions checkable.** Each decision record has a "rules for agents and reviewers" section. One concrete rule ("no discount fields, even unused") catches more than a paragraph of reasoning.
- **Keep the PRD living.** When a decision changes, add a new record that supersedes the old one and add a line to the PRD's change history. Don't rewrite history.
- **Approval means a person looked.** An agent can pre-fill a gate checklist; a named human signs it.

## FAQ

**Do I need to use the AWS Labs AI-DLC tooling to use these templates?**
No. The templates follow the same phases and approval-gate idea, but they are plain markdown and work with any agent, tracker or wiki. If you do use [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows), these templates work alongside its generated artifacts as team-facing documents.

**Can I use these for work that isn't AI-assisted?**
Yes. They are ordinary product and engineering documents. The agent-specific parts (handoff, intent review, checkable decision rules) are simply most valuable when an agent writes the code.

**Can I change them?**
Yes, MIT licensed. Copy, rename, cut sections. If you make something better, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Why we made this

For the past six months, every feature of SignalsAI has been built this way: it starts as a living PRD, goes through a spec and an agent handoff, and a person reviews the AI-written PR against the spec and decisions before it merges. Our team works from adapted versions of these templates. This repo is the general-purpose version we can share.

Parts of it come from our own misses. We often have several coding agents working in parallel on separate branches. In November 2026, two PRs each added a database migration with the same version number. Each PR was fine on its own, but once both were merged the service would not start and the deploy failed. It wasn't the only time the numbers collided. That is why the PR gate in [approval-gate-checklist.md](templates/approval-gate-checklist.md) asks you to check a branch against current `main`, not the `main` it started from.

Maintained by [@ShalineeSingh](https://github.com/ShalineeSingh). Questions and suggestions are welcome in [Discussions](https://github.com/OrgSignals/ai-dlc-templates/discussions).

## Related

- [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows): the open AI-DLC methodology and workflow rules for AI coding agents
- [What is AI-DLC?](https://orgsignals.com/ai-dlc/what-is-ai-dlc)
- [Kill the sprint](https://orgsignals.com/ai-dlc/kill-the-sprint)

## License

[MIT](LICENSE)

---

Maintained by the team at SignalsAI (orgsignals.com), a shared workspace for running AI-DLC as a team.
