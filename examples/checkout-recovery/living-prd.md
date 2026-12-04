# Checkout recovery — Living PRD

| Field | Value |
| --- | --- |
| Status | Approved |
| Owner | Priya, Product Manager |
| Approvers | Priya (product), Marcus (engineering), Aiko (design) |
| Last updated | 2026-10-06 |
| Links | [Spec](technical-spec.md) · [No-discounts decision](decision-no-discounts-in-v1.md) |

## 1. Intent
Recover revenue from shoppers who start checkout, give us their email, and leave without buying, without training them to wait for a discount.

## 2. Problem and evidence
- 68% of sessions that reach checkout do not complete an order (analytics, Aug–Sep 2026).
- 41% of those abandoned checkouts have an email address entered and marketing consent ticked: about 9,800 carts a month, average cart value $86.
- Support logs show 23 tickets in two months from shoppers asking "where did my cart go?" after switching devices.
- We currently send nothing after an abandoned checkout.

## 3. Users

| User | Goal | Current pain |
| --- | --- | --- |
| Interrupted shopper | Finish a purchase they meant to make | Loses the cart when they switch device or come back later |
| Comparison shopper | Decide between us and a competitor | No reminder; forgets us |
| Marketing team | Grow revenue from existing traffic | No owned channel for checkout drop-off |
| Support team | Fewer "lost cart" tickets | Has to rebuild carts by hand |

## 4. Success measures

| Measure | Baseline | Target | Guardrail? |
| --- | --- | --- | --- |
| Recovered orders ÷ abandoned checkouts with consented email (7-day attribution) | 0% | 4% within 60 days | No |
| Recovered revenue per month | $0 | $30k | No |
| Unsubscribe rate per reminder email | n/a | < 0.5% | **Yes** |
| Spam complaint rate | n/a | < 0.1% | **Yes** |
| Average order discount rate (store-wide) | 6.2% | Must not rise | **Yes** |

## 5. Scope

### In scope (this version)
- Up to two reminder emails per abandoned checkout (60 minutes and 24 hours after last cart activity).
- Reminder links restore the exact cart on any device.
- All reminders stop as soon as the shopper buys, on any channel.
- Consent, unsubscribe and suppression rules applied.
- Attribution reporting for recovered orders.

### Out of scope (this version)
- SMS, push or WhatsApp reminders.
- Discount codes, free shipping or any incentive.
- Browse abandonment (viewed products, no cart).
- Shoppers who never entered an email.
- Personalised product recommendations in the email.
- A/B testing infrastructure (we will compare against a holdout manually).

### Later (candidate for next intent)
- SMS for shoppers who opted in to texts.
- Testing reminder timing.
- Capturing email earlier in checkout.

## 6. Requirements

| Requirement | Priority |
| --- | --- |
| A shopper who entered an email with consent and left items in checkout gets a reminder 60 minutes after their last cart activity. | Must |
| If they still haven't bought, they get a second and final reminder 24 hours after last activity. | Must |
| No reminder is ever sent after the shopper has bought, whichever device or channel they bought on. | Must |
| The email link opens the same cart, with current prices, on any device. | Must |
| No reminders without marketing consent; every email has one-click unsubscribe. | Must |
| Reminder emails contain no discount, coupon or incentive. | Must |
| Marketing can see recovered orders and revenue per week. | Should |
| If the cart is emptied, reminders stop. | Should |

## 7. Decisions log

| Decision | Date | Owner |
| --- | --- | --- |
| Email only in v1; no SMS or push. Email reaches 41% of abandoned checkouts, SMS under 3%. | 2026-09-22 | Priya |
| Stop every pending reminder the moment an order exists for the same cart or email, and check again immediately before each send. | 2026-09-22 | Marcus |
| No discounts or incentives in v1 reminders ([record](decision-no-discounts-in-v1.md)). | 2026-09-24 | Priya |

## 8. Open questions

| # | Question | Owner | Needed by | Status |
| --- | --- | --- | --- | --- |
| Q1 | Do we need a holdout group to measure true lift? | Priya | 2026-09-30 | Answered: yes, 10% holdout, no email sent |
| Q2 | Should the 24-hour reminder go out at night local time? | Aiko | 2026-10-03 | Answered: delay to 08:00 local if it falls 22:00–08:00 |

## 9. Risks and dependencies
- Depends on the existing email provider wrapper and its suppression list.
- Risk: shoppers feel watched. Mitigated by plain, helpful copy and two emails maximum.
- Risk: reminders after purchase damage trust. Mitigated by the stop-after-purchase decision and a send-time check.

## 10. Change history

| Date | Change | Why | By |
| --- | --- | --- | --- |
| 2026-09-18 | Created | Intent from Q4 planning | Priya |
| 2026-09-22 | Added email-only and stop-after-purchase decisions; SMS moved to out of scope | Plan review | Priya |
| 2026-09-24 | Added no-discounts decision, requirement and discount-rate guardrail | Finance concern about discount training | Priya |
| 2026-10-03 | Q1, Q2 answered; quiet hours added to the second reminder | Design review | Aiko |
| 2026-10-06 | Status → Approved | Plan and spec reviews passed | Marcus |
