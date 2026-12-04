# Decision: No discounts or incentives in v1 reminder emails

| Field | Value |
| --- | --- |
| Status | Accepted |
| Owner | Priya, Product Manager |
| Date decided | 2026-09-24 |
| Consulted | Lena (marketing), Omar (finance), Marcus (engineering) |
| Linked requirement / PR | "Reminder emails contain no discount, coupon or incentive" in the [PRD](living-prd.md) |
| Supersedes | none |

## Context
Marketing proposed a 10% code in the second reminder, as many stores do. Finance pointed out that once shoppers learn that abandoning checkout produces a code, some will abandon on purpose, and our store-wide discount rate (6.2%) will rise. We don't yet know how many carts a plain reminder recovers on its own.

## Options considered

### Option A: No incentive in any reminder
- Pros: Measures the pure value of a reminder; no margin cost; no discount training.
- Cons: Probably a lower recovery rate than with a code.
- Cost / effort: None extra.

### Option B: 10% code in the second reminder only
- Pros: Industry-common; likely lifts recovery.
- Cons: Margin cost on every recovered order; risk of teaching shoppers to abandon; codes leak to coupon sites.
- Cost / effort: Code generation, single-use enforcement, finance reporting.

### Option C: Free shipping in the second reminder
- Pros: Cheaper than a percentage discount.
- Cons: Same training risk; needs shipping-rule changes.
- Cost / effort: Medium.

## Decision
We will not include any discount code, free-shipping offer, price reduction or incentive wording in v1 reminder emails.

## Reason
We need a clean baseline of what a reminder alone recovers before paying for incentives. If plain reminders reach the 4% target, an incentive is unnecessary cost.

## Consequences
- Email copy focuses on convenience: the cart is saved, here's the link.
- The email payload has no discount-related fields, even unused ones.
- An incentive test becomes a possible later intent, compared against this baseline.

## Rules for agents and reviewers
- No `discount`, `coupon`, `promo` or `incentive` fields in the reminder email payload or template, including "unused for now".
- No copy promising savings, "% off", "free shipping" or urgency tied to price.
- A test asserts both reminder templates contain no discount language.

## Revisit when
Recovery rate is below 3% after 60 days of full rollout.
