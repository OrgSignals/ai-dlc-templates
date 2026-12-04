# Agent handoff

## When to use this

Use an agent handoff when a developer starts a coding agent (Claude Code, Cursor, Codex or similar) on a piece of approved work. The agent only knows what is in its context window; this template is the context package that makes its first attempt close to right. It points to the spec and decisions rather than copying them, states the boundaries the agent must stay inside, says how to verify the work, and says when to stop and ask. Paste it as the first message of the session, or save it next to the code and tell the agent to read it. One handoff per task: if the task changes, write a new one.

---

## Template

```markdown
# Handoff: <task in one line>

## Goal
<!-- What "done" looks like in one or two sentences, in terms of behaviour. -->

## Read first
<!-- Links or paths the agent must read before writing code. Keep the list
     short: spec, relevant decisions, one or two example files. -->
- Spec: `<path or URL>`
- Decisions that apply: `<paths or URLs>`
- Pattern to copy: `<path/to/similar/feature>`

## Scope of this task
<!-- Which part of the spec this session covers. If the spec is big,
     split it across handoffs. -->
- Covers:
- Does not cover (separate task):

## Boundaries
<!-- Hard rules. Be specific; agents follow literal instructions well. -->
- Only change files under: `<paths>`
- Do not change: `<public APIs, schemas, shared config>`
- Do not add dependencies without asking
- Do not refactor unrelated code
- <decision-derived rules, e.g. "never send a discount code">

## Environment
<!-- How to run, build and test. Exact commands. -->
- Install: `<cmd>`
- Run locally: `<cmd>`
- Tests for this area only: `<cmd>`
- Typecheck / lint: `<cmd>`

## How to verify
<!-- What the agent must do before saying it is finished. -->
1. Add or update tests for the behaviour you built
2. Run: `<narrow test command>` — must pass
3. Run: `<typecheck/lint>` — must pass
4. Summarise: files changed, what was built, commands run and results

## Stop and ask when
<!-- The conditions under which the agent should pause instead of guessing. -->
- The spec and the existing code disagree
- A change outside the allowed paths seems necessary
- An acceptance criterion is ambiguous
- A test you did not touch starts failing

## Deliverable
<!-- What you want at the end: a branch, a PR, a draft, a plan only. -->
- Branch: `<name>`
- Open a PR against `main` using the PR template; do not merge
```

---

## Common mistakes

1. **Pasting the whole PRD instead of pointing to the spec.** More context is not better context. Give the agent the spec, the decisions that apply, and one example file; let it ask for more.
2. **No "stop and ask" rules.** Without them the agent resolves every ambiguity by guessing, confidently. Tell it which situations deserve a question.
3. **No verification step.** "Implement AC1–AC3" without "run these tests and report the result" gets you code that looks done. Make the evidence part of the deliverable.
