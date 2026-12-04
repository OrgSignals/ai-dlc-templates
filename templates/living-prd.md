# Living PRD

## When to use this

Use a living PRD when a feature will be built in several passes by people and coding agents, and the "why" has to stay true while the "how" changes. Start it in Ideation, keep it open through Construction, and update it every time a decision lands or scope moves. Unlike a one-off PRD, this document is never "done": it is the single place an agent or a new teammate reads to learn what the feature is for, who it serves, what is in and out, and what was decided along the way. If it disagrees with the code, one of them is wrong and someone has to say which.

---

## Template

```markdown
# <Feature name> — Living PRD

| Field | Value |
| --- | --- |
| Status | Draft / In review / Approved / Building / Shipped / Retired |
| Owner | <name, role> |
| Approvers | <product>, <engineering>, <design> |
| Last updated | <YYYY-MM-DD> |
| Links | <tracker item>, <spec>, <decision records>, <release notes> |

## 1. Intent
<!-- One or two sentences. The outcome you want in the world, not the feature.
     Good: "Recover revenue from shoppers who leave at checkout."
     Bad: "Build an abandoned-cart email service." -->

## 2. Problem and evidence
<!-- What is happening today, and how you know. Numbers, support tickets,
     interview quotes, funnel data. Link the source. -->

## 3. Users
<!-- Who is affected, in plain terms. One line per user type: who they are,
     what they are trying to do, what gets in their way. -->

| User | Goal | Current pain |
| --- | --- | --- |
|  |  |  |

## 4. Success measures
<!-- How you will know it worked, with a baseline and a target.
     Also one guardrail metric you must NOT make worse. -->

| Measure | Baseline | Target | Guardrail? |
| --- | --- | --- | --- |
|  |  |  |  |

## 5. Scope

### In scope (this version)
- 
- 

### Out of scope (this version)
<!-- Say what you are deliberately NOT doing. Agents fill gaps with
     plausible features; this list is how you stop them. -->
- 
- 

### Later (candidate for next intent)
-

## 6. Requirements
<!-- Each requirement is testable. Acceptance criteria live in the technical
     spec; here, state the behaviour a user would notice. -->

| Requirement | Priority |
| --- | --- |
|  | Must |
|  | Should |

## 7. Decisions log
<!-- One line per decision. Write the full reasoning in a decision record
     for anything non-obvious. Never delete a row; supersede it. -->

| Decision | Date | Owner |
| --- | --- | --- |
|  |  |  |

## 8. Open questions
<!-- Things nobody has decided yet. Each has an owner and a "needed by" date.
     When answered, move it to the decisions log. -->

| # | Question | Owner | Needed by | Status |
| --- | --- | --- | --- | --- |
| Q1 |  |  |  | Open |

## 9. Risks and dependencies
-

## 10. Change history
<!-- Every edit that changes meaning: scope, requirements, measures.
     Typos don't need a row. -->

| Date | Change | Why | By |
| --- | --- | --- | --- |
|  | Created |  |  |
```

---

## Common mistakes

1. **Writing the solution as the intent.** "Build X" leaves no room to judge whether X worked. State the outcome, then let the spec describe X.
2. **An empty out-of-scope list.** Coding agents expand into whatever is not forbidden. If you have not written down what you are not doing, expect it in the PR.
3. **Editing decisions in place.** Changing a past decision's text erases why the code looks the way it does. Add a new decision that supersedes the old one and note it in the change history.
