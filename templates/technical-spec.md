# Technical spec

## When to use this

Use a technical spec once the living PRD is approved and before any coding agent writes production code. It turns intent and requirements into something an agent can build from without guessing: the constraints it must respect, the interfaces it must create or change, numbered acceptance criteria it must satisfy, and an explicit list of what it must not touch. A good spec is short enough to paste into an agent's context and precise enough that two different agents would produce PRs a reviewer could compare line by line. Engineering writes it; product and QA review the acceptance criteria.

---

## Template

```markdown
# Spec: <Feature or unit name>

| Field | Value |
| --- | --- |
| Status | Draft / Approved / Superseded |
| Author | <name> |
| Approver | <tech lead> |
| PRD | <link> |
| Decisions that apply | <links> |
| Last updated | <YYYY-MM-DD> |

## 1. Summary
<!-- Three sentences max: what will exist after this ships that doesn't now. -->

## 2. Constraints
<!-- Hard rules. Things the agent must not violate even if it seems better.
     Include: stack/framework, existing patterns to follow (with file paths),
     performance budgets, security/privacy rules, compatibility. -->
- Stack:
- Follow existing pattern in: `<path/to/example>`
- Performance:
- Security / privacy:
- Must not change: `<paths, public APIs, schemas>`

## 3. Design
<!-- Enough for a reviewer to follow. A short flow or sequence is better
     than prose. Link mockups for UI work. -->

## 4. Interfaces
<!-- Every new or changed contract. Exact names and shapes; this is what
     the agent will implement literally. -->

### Data model
<!-- New tables/fields/migrations, with types and defaults. -->

### API / events
<!-- Endpoint or event name, request, response, errors. -->

### UI
<!-- Screens/components touched, states (empty, loading, error, success). -->

### Configuration / flags
<!-- Feature flags, env vars, defaults per environment. -->

## 5. Acceptance criteria
<!-- Numbered, testable, Given/When/Then. QA writes tests from this list and
     reviewers check the PR against it, so anything not here will not be
     built or tested. -->

| ID | Given / When / Then |
| --- | --- |
| AC1 | Given ..., when ..., then ... |
| AC2 |  |

## 6. Out of scope
<!-- Explicit. Things an agent might reasonably add that you do NOT want
     in this PR: refactors, adjacent features, "nice to have" UI polish. -->
- 

## 7. Rollout and rollback
<!-- How it is turned on, who sees it first, how to turn it off. -->

## 8. Observability
<!-- What to log/measure so you can tell it works in production. -->

## 9. Open questions
<!-- Anything unresolved blocks approval. Move answers to decision records. -->
```

---

## Common mistakes

1. **Acceptance criteria that describe implementation instead of behaviour.** "Use a cron job" is a constraint or design note; "Given a cart abandoned 60 minutes ago, an email is queued" is an acceptance criterion. Keep them separate so tests survive refactors.
2. **Vague constraints.** "Follow our conventions" means nothing to an agent. Point at a real file to copy the pattern from.
3. **Leaving out-of-scope empty.** Agents tidy, refactor and add features they think you will like. List the tempting extras by name so the PR stays reviewable.
