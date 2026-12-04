# Test plan from spec

## When to use this

Use this when a technical spec is approved and QA needs test cases that prove the acceptance criteria, not just the happy path. Each test case names the acceptance criterion it proves, so nothing in the spec goes untested. Write it during Inception, in parallel with construction, so the coding agent can be told which cases its automated tests must cover and QA is ready to verify the moment the PR lands. It is equally useful as input to an agent that generates the automated tests: hand it this plan, not the vague request "write tests".

---

## Template

```markdown
# Test plan: <feature name>

| Field | Value |
| --- | --- |
| Spec | <link>, version/date |
| Author | <QA name> |
| Reviewed by | <engineer>, <product> |
| Environments | <local / staging / production-like> |
| Last updated | <YYYY-MM-DD> |

## 1. Test cases
<!-- One block per case. Include at least one negative or edge case per
     acceptance criterion: empty input, boundary values, wrong state,
     duplicate events, failure of a dependency. Add a case that proves each
     important decision still holds (e.g. "no discount ever appears"). -->

### TC1 — <short name> (covers AC1)
- Type: Happy path / Edge / Negative / Regression
- Preconditions:
- Steps:
  1. 
  2. 
- Expected result:
- Test data:
- Automated in: `<test file path>` or "manual"

### TC2 — <short name> (covers AC1)
- Type:
- Preconditions:
- Steps:
- Expected result:

## 2. Non-functional checks
<!-- Only what the spec constrains: performance, accessibility, security,
     privacy, compatibility. -->
- 

## 3. Out of scope for testing
<!-- What you are deliberately not testing and why. -->
- 

## 4. Results
<!-- Fill in when executed. -->

| Run date | Build / PR | Passed | Failed | Blocked | Notes |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
```

---

## Common mistakes

1. **Testing what was built instead of what was specified.** Deriving cases from the PR means you confirm the agent's interpretation. Write cases from the spec before reading the code.
2. **Only happy paths.** Agents handle the obvious path well; bugs live in duplicates, timing, empty states and failed dependencies. Every criterion needs at least one edge or negative case.
3. **Not testing decisions.** Decisions get reversed quietly in later PRs. A test that asserts the decision ("no discount in emails") is the cheapest guard you have.
