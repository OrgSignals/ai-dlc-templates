# PR intent review

## When to use this

Use an intent review on any pull request where a coding agent wrote most of the code. A normal code review asks "is this code good?"; an intent review first asks "is this the change we approved?" AI-written PRs are usually clean, well-tested and confidently described, which makes it easy to approve a PR that solves a slightly different problem, adds unrequested behaviour, or quietly reverses a decision. Work through this template with the approved spec and decision records open beside the diff. It also works well as a prompt for a second agent doing a first-pass review, with a human making the final call.

---

## Template

```markdown
# Intent review: <PR title> (#<number>)

| Field | Value |
| --- | --- |
| Reviewer | <name> |
| Spec | <link> |
| Decisions checked | <links> |
| Date | <YYYY-MM-DD> |
| Verdict | Approve / Request changes / Reject (wrong intent) |

## 1. Intent match
<!-- In your own words, what does this PR do? Then compare with the spec
     summary. If you can't state it in two sentences, the PR is too big. -->
- What the PR does:
- What the spec asked for:
- Match? Yes / Partly / No

## 2. Does it do what the spec says?
<!-- Check behaviour against the spec's acceptance criteria yourself. Trust
     a test or a manual check you did, not the PR description's say-so. -->
- [ ] The behaviour the spec asks for is implemented
- [ ] It is tested, and you have seen the tests run
- Gaps found:

## 3. Scope creep
<!-- Anything in the diff the spec didn't ask for.
     Check the spec's out-of-scope list explicitly. -->
- [ ] No new features beyond the spec
- [ ] No unrelated refactors or renames
- [ ] No new dependencies without a decision
- [ ] Files changed are where the spec/handoff expected
- Extras found:

## 4. Decisions respected
<!-- Does the code respect the decisions that apply? Look for quiet
     reversals: a config default, a fallback path, a "temporary" branch. -->
- [ ] No decision is contradicted
- Concerns:

## 5. Tests are real
- [ ] Tests fail without the change (or would, by inspection)
- [ ] Tests assert behaviour, not implementation details
- [ ] No tests deleted, skipped or loosened to make them pass
- [ ] Test commands and results are in the PR description

## 6. Risk check
- [ ] No secrets, keys or personal data in code, logs or fixtures
- [ ] Error and empty states handled as the spec says
- [ ] Migrations are reversible or the rollback is documented
- [ ] Performance constraints from the spec are respected

## 7. Comments for the author / agent
<!-- Concrete, quotable instructions. If an agent will address them, write
     them as instructions: "Remove the discount banner in CartEmail.tsx;
     the no-discounts decision rules it out." -->
- 

## 8. Spec feedback
<!-- Did the review reveal a gap in the spec itself? Note it so the spec
     (not just this PR) gets fixed. -->
- 
```

---

## Common mistakes

1. **Reviewing the PR description instead of the diff.** Agents write persuasive summaries. Verify each claim against the code and the test output.
2. **Treating "extra but harmless" as fine.** Unrequested behaviour is untested against intent and becomes a support burden. Ask for it to be removed or specified properly.
3. **Fixing the code but not the spec.** If the agent misread an ambiguous criterion, the next agent will too. Update the spec when the review exposes a gap.
