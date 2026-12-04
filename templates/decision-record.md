# Decision record

## When to use this

Write a decision record whenever a choice would surprise someone reading the code or the PRD six months from now: a scope cut, a technology choice, a trade-off between two user needs, or a rule an agent must follow. One file per decision. It takes ten minutes and saves the conversation from being re-litigated every sprint, every new hire, and every time an agent "helpfully" undoes it. Link it from the living PRD's decisions log and from the PR that implements it.

---

## Template

```markdown
# Decision: <Decision in one short sentence>

| Field | Value |
| --- | --- |
| Status | Proposed / Accepted / Superseded / Rejected |
| Owner | <the one person accountable for this decision> |
| Date decided | <YYYY-MM-DD> |
| Consulted | <names or roles> |
| Linked requirement / PR | <requirement or PR this decision shapes> |
| Supersedes | <earlier decision, or "none"> |

## Context
<!-- What forced a decision now? Facts, constraints, deadlines.
     Write it so someone with no meeting context understands. -->

## Options considered
<!-- At least two. Include "do nothing" if it was a real option.
     Be fair to the options you did not pick. -->

### Option A: <name>
- Pros:
- Cons:
- Cost / effort:

### Option B: <name>
- Pros:
- Cons:
- Cost / effort:

## Decision
<!-- "We will ..." One paragraph. Specific enough that an agent could
     check a PR against it. -->

## Reason
<!-- Why this option beat the others. Name the deciding factor. -->

## Consequences
<!-- What becomes easier, what becomes harder, what we must now do. -->
- 

## Rules for agents and reviewers
<!-- Optional but valuable: the decision as checkable rules.
     e.g. "No code path may send a discount code in v1." -->
- 

## Revisit when
<!-- The condition that should reopen this decision.
     e.g. "Recovery rate below 3% after 60 days." -->
```

---

## Common mistakes

1. **No single owner.** "The team decided" means nobody can answer follow-up questions or reopen it. Name one person.
2. **Only recording the winner.** Without the rejected options, the next person proposes them again. Write down what you said no to and why.
3. **Decisions that cannot be checked.** "We'll keep it simple" can't be enforced in review. Add at least one concrete rule a reviewer or agent can verify in a diff.
