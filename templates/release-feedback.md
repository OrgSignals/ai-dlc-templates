# Release feedback

## When to use this

Use this after a release has been in users' hands long enough to learn something: usually one to four weeks. It closes the AI-DLC loop by recording what actually shipped (which is rarely exactly what was specified), what the numbers and users said, and what should become the next intent. Without it, the living PRD drifts from reality and the next cycle starts from opinions instead of evidence. Product owns it; engineering, design, QA and support contribute. The output feeds straight into the next living PRD or a new one.

---

## Template

```markdown
# Release feedback: <feature name> <version>

| Field | Value |
| --- | --- |
| Released | <YYYY-MM-DD>, to <audience / % rollout> |
| Review date | <YYYY-MM-DD> |
| Owner | <name> |
| PRD | <link> |
| Release notes | <link> |

## 1. What shipped
<!-- Compare with the approved scope. Be honest about cuts and additions. -->

| Planned scope item | Shipped? | Notes |
| --- | --- | --- |
|  | Yes / Partly / No |  |

- Not shipped and why:
- Shipped but not in the original spec, and why:

## 2. Results against success measures
<!-- Same measures as the PRD. Show baseline, target, actual. -->

| Measure | Baseline | Target | Actual | Verdict |
| --- | --- | --- | --- | --- |
|  |  |  |  | Hit / Missed / Too early |
| Guardrail: |  |  |  |  |

## 3. What users said
<!-- Direct quotes beat summaries. Note the source and how many people
     said something similar. Include the unflattering ones. -->

| Theme | Example (quote or ticket) | Source | Count |
| --- | --- | --- | --- |
|  |  |  |  |

## 4. What broke or surprised us
<!-- Incidents, bugs found after release, unexpected usage patterns. -->
- 

## 5. Process notes
<!-- Short. Where did the spec, the agent, the review or a gate miss
     something? What will you change next cycle? -->
- Spec gaps:
- Agent / review misses:
- Gate that should have caught it:

## 6. Decisions to revisit
<!-- Any decision record whose "revisit when" condition is now met. -->

| Decision | Revisit because | Owner |
| --- | --- | --- |
|  |  |  |

## 7. Next intent
<!-- The candidate outcomes for the next cycle, ranked. Each should be
     specific enough to start a living PRD from. -->
1. 
2. 

## 8. Updates made
- [ ] Living PRD change history updated
- [ ] Decision records superseded where needed
- [ ] Next intent added to the backlog / roadmap
```

---

## Common mistakes

1. **Reporting output, not outcome.** "Shipped 14 tickets" says nothing. Report against the success measures set in the PRD, including the guardrail.
2. **Only collecting good news.** Support tickets and churned users carry the most useful signal. Ask support and look for complaints on purpose.
3. **Feedback that goes nowhere.** If the "next intent" section doesn't turn into a PRD or a backlog item with an owner, the loop stays open. Tick the updates checklist before closing the review.
