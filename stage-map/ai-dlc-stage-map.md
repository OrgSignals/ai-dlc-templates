# AI-DLC stage map: which template to use in each phase

This page lists the five phases of the AI-Driven Development Lifecycle (AI-DLC) and which template in this repo helps in each one.

**Methodology source.** AI-DLC is an open methodology published by AWS Labs in [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows). Phase names and stage lists below follow that repository. The template column is this repo's suggestion, not part of the upstream specification. Read the upstream docs for the full methodology, its stages, approval gates and workflow profiles.

## Phases and templates

| Phase | Purpose | Template(s) |
| --- | --- | --- |
| **1. Initialization** | Set up the workspace so people and agents share the same context | [agent-handoff.md](../templates/agent-handoff.md) (its boundaries and environment sections make good standing agent instructions) |
| **2. Ideation** | Decide what is worth building and why | [living-prd.md](../templates/living-prd.md), [decision-record.md](../templates/decision-record.md), [approval-gate-checklist.md](../templates/approval-gate-checklist.md) (plan gate) |
| **3. Inception** | Turn intent into something buildable and testable | [technical-spec.md](../templates/technical-spec.md), [test-plan-from-spec.md](../templates/test-plan-from-spec.md), [approval-gate-checklist.md](../templates/approval-gate-checklist.md) (spec gate) |
| **4. Construction** | Build it with coding agents, under human review | [agent-handoff.md](../templates/agent-handoff.md), [pr-intent-review.md](../templates/pr-intent-review.md), [approval-gate-checklist.md](../templates/approval-gate-checklist.md) (PR gate) |
| **5. Operation** | Ship it, run it, learn from it | [approval-gate-checklist.md](../templates/approval-gate-checklist.md) (release gate), [release-feedback.md](../templates/release-feedback.md) |

## Upstream stages per phase

For reference, the stages each phase contains in [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) (not every workflow profile runs every stage):

- **Initialization:** workspace detection, workspace scaffold, state init
- **Ideation:** intent capture, market research, feasibility, scope definition, rough mockups, team formation, approval handoff
- **Inception:** reverse engineering, practices discovery, requirements analysis, user stories, domain design, contract design, refined mockups, units generation, delivery planning
- **Construction:** functional design, NFR requirements, NFR design, infrastructure design, code generation, build and test, CI pipeline
- **Operation:** environment provisioning, deployment pipeline, deployment execution, observability setup, performance validation, incident response, feedback and optimisation

## Example

[examples/checkout-recovery](../examples/checkout-recovery/) shows a filled-in PRD, decision record and spec for one feature.
