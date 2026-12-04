# Approval gate checklist

## When to use this

AI-DLC keeps humans in charge by putting an explicit approval gate between stages: the agent proposes, a named person approves, and only then does work move on. Use this checklist at each of the four gates most teams need: **plan** (is this the right thing to build?), **spec** (is it specified well enough to build?), **PR** (does the code do what was approved?), and **release** (is it safe to put in front of users?). Copy the section for the gate you are at into the work item or PR, tick what is true, and record who approved and when. A gate with an unchecked box is either a "no" or a written exception.

---

## Template

```markdown
# Approval gate: <Plan / Spec / PR / Release> — <feature name>

| Field | Value |
| --- | --- |
| Approver | <name, role> |
| Date | <YYYY-MM-DD> |
| Result | Approved / Approved with exceptions / Rejected |
| Artifact reviewed | <link to PRD / spec / PR / release candidate> |

<!-- Use only the section for the gate you are at. -->

## Gate 1 — Plan (end of Ideation)
- [ ] Intent is an outcome, not a solution
- [ ] Users and the problem are backed by evidence (linked)
- [ ] Success measure has a baseline, target and a guardrail
- [ ] In-scope and out-of-scope lists are both filled in
- [ ] Open questions each have an owner and a date
- [ ] It is worth doing now versus the other things we could do

## Gate 2 — Spec (end of Inception)
- [ ] Every Must requirement is covered by the acceptance criteria
- [ ] Every acceptance criterion is testable (Given/When/Then)
- [ ] Constraints name real files or patterns to follow
- [ ] Interfaces (data, API, UI, flags) are written out, not implied
- [ ] Out-of-scope list names the tempting extras
- [ ] Relevant decisions are recorded and linked
- [ ] QA has read the acceptance criteria and can derive tests from them
- [ ] No open question blocks construction

## Gate 3 — PR (during Construction)
- [ ] PR links the spec and lists the acceptance criteria it covers
- [ ] Each covered criterion has a test, and the tests were run (command + result in the PR)
- [ ] No behaviour outside the spec (check the out-of-scope list)
- [ ] No decision record is contradicted
- [ ] Changes outside the expected files are explained
- [ ] Checked against current `main`, not the `main` the branch started from: nothing collides with other recently merged PRs (migration numbers, shared config, IDs)
- [ ] Security / privacy constraints hold (secrets, PII, auth)
- [ ] A human has read the diff, not just the summary
<!-- Use pr-intent-review.md for the full review. -->

## Gate 4 — Release (start of Operation)
- [ ] Test plan executed; failures are fixed or accepted in writing
- [ ] Rollout plan and rollback path are written and tested
- [ ] Monitoring/alerts exist for the success measure and guardrail
- [ ] Support / customer-facing teams know what is changing
- [ ] Release notes written in user language
- [ ] Owner named for the first week after release

## Exceptions
<!-- Any unchecked box that you are approving anyway: what, why, who
     accepts the risk, and by when it gets fixed. -->

| Item | Why accepted | Risk owner | Fix by |
| --- | --- | --- | --- |
|  |  |  |  |
```

---

## Common mistakes

1. **Letting the agent approve its own work.** The agent can pre-fill the checklist, but the approver must be a named person who actually looked. Approval by summary is not approval.
2. **Skipping the spec gate because the PR gate exists.** Fixing a wrong spec in review means throwing away generated code. The spec gate is the cheapest place to catch it.
3. **Silent exceptions.** Ticking a box that is not true to keep things moving destroys the gate's value. Write the exception down with an owner instead.
