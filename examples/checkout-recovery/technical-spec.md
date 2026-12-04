# Spec: Checkout recovery emails (v1)

| Field | Value |
| --- | --- |
| Status | Approved |
| Author | Marcus, Engineering Lead |
| Approver | Marcus (tech), Priya (acceptance criteria), Sam (QA) |
| PRD | [living-prd.md](living-prd.md) |
| Decisions that apply | Email only; stop after purchase (both in the PRD decisions log); [no discounts in v1](decision-no-discounts-in-v1.md) |
| Last updated | 2026-10-06 |

## 1. Summary
When a shopper with marketing consent enters their email at checkout and leaves items unbought, we schedule up to two reminder emails (60 minutes and 24 hours after last cart activity). Each email links back to a restored cart. Any purchase by that cart or email stops the sequence immediately and is re-checked before every send.

## 2. Constraints
- Stack: existing Node/TypeScript backend, Postgres, existing job runner.
- Follow existing pattern in: `src/jobs/order-review-request/` (scheduled email job with idempotent sends).
- Send email only through `src/notifications/email/send.ts`, which applies the suppression list. No other channel.
- Compare emails lower-cased and trimmed everywhere (web and app capture them differently).
- Performance: the job must process 1,000 due sequences in under 60 seconds.
- Privacy: do not log full email addresses; log the sequence ID.
- Must not change: the `orders` schema, checkout UI, or the public cart API response shape.

## 3. Design
1. Checkout emits `checkout.email_captured {cart_id, email, marketing_consent}` (already exists).
2. If consent is true and the cart has items, create or update a `cart_recovery_sequences` row with `next_send_at = last_activity_at + 60 min`.
3. Any `cart.updated` event moves `last_activity_at` and reschedules step 1 if not yet sent.
4. Job `checkout-recovery-send` runs every 5 minutes, picks due rows (`status in (scheduled, sent_1)` and `next_send_at <= now`) with `FOR UPDATE SKIP LOCKED`.
5. For each row: check for an order matching `cart_id` or `email` created after `created_at`. If found → `stopped_purchased`. Else send, then advance status. If the order check errors, skip and retry; never send.
6. Listener on `order.completed` sets matching sequences to `stopped_purchased`.
7. Listener on `cart.emptied` sets matching sequences to `stopped_cart_empty`.

## 4. Interfaces

### Data model
New table `cart_recovery_sequences`:

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | |
| cart_id | uuid, unique | One sequence per cart |
| email | text | Stored lower-cased and trimmed |
| channel | text, default `'email'` | Only `'email'` in v1 |
| status | enum | `scheduled`, `sent_1`, `sent_2`, `stopped_purchased`, `stopped_unsubscribed`, `stopped_cart_empty`, `expired` |
| last_activity_at | timestamptz | |
| next_send_at | timestamptz, nullable | Indexed |
| holdout | boolean | 10% of sequences, never sent |
| created_at / updated_at | timestamptz | |

### API / events
- Consumes: `checkout.email_captured`, `cart.updated`, `cart.emptied`, `order.completed`, `email.unsubscribed`.
- Emits: `checkout_recovery.sent {sequence_id, step}`, `checkout_recovery.stopped {sequence_id, reason}`.
- New route `GET /cart/restore?token=…`: signed token (cart_id, exp = 7 days). Valid → redirect to `/checkout` with cart loaded. Invalid/expired → `/cart` with message "This link has expired. Your cart may still be saved if you're signed in."

### UI
- Two email templates: `checkout-recovery-1`, `checkout-recovery-2`. Content: product image, name, quantity and current price for up to 3 items, "+ N more" if more, one button "Return to your cart", unsubscribe link.
- No changes to site UI except the expired-link message on `/cart`.

### Configuration / flags
- `checkout_recovery_email` (default off; staging on). Rollout 10% → 50% → 100% by cart ID hash.
- `CHECKOUT_RECOVERY_DELAYS` = `60m,24h`.
- Quiet hours: if a second-reminder send falls 22:00–08:00 in the shopper's time zone, move it to 08:00.

## 5. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC1 | Given a consented shopper entered an email and left items in checkout, when 60 minutes pass with no cart activity and no order, then reminder 1 is sent. |
| AC2 | Given reminder 1 was sent and no order exists, when 24 hours have passed since last cart activity, then reminder 2 is sent (after quiet hours), and no further reminders are ever sent. |
| AC3 | Given a sequence is scheduled or partly sent, when `order.completed` arrives for the same cart or the same email (ignoring case and whitespace), then the sequence becomes `stopped_purchased` and no further emails are sent. |
| AC4 | Given a send is due, when an order for that cart or email exists at send time (even if the event has not been processed), then no email is sent and the sequence is stopped. |
| AC5 | Given a shopper opens the restore link within 7 days on any device, then they land on checkout with the same items at current prices; given the link is expired or invalid, then they see the expired-link message. |
| AC6 | Given a shopper without marketing consent, or on the suppression list, then no sequence is created and no email is sent. |
| AC7 | Given any reminder email, then it contains no discount code, coupon, free-shipping offer or price-reduction wording. |
| AC8 | Given a reminder email, when the shopper clicks unsubscribe, then they are suppressed in one click and the sequence becomes `stopped_unsubscribed`. |
| AC9 | Given the cart changed after reminder 1, when reminder 2 is sent, then it shows the current cart contents. |
| AC10 | Given a scheduled sequence, when the cart is emptied, then the sequence becomes `stopped_cart_empty`. |
| AC11 | Given recovered orders exist, then the weekly marketing report shows sequences started, emails sent, recovered orders and revenue, with the holdout group shown separately. |

## 6. Out of scope
- SMS, push or any channel besides email.
- Any discount, coupon or promo field, even unused.
- Changes to checkout UI or to how email is captured.
- Product recommendations in the email.
- A generic A/B testing framework.
- Refactoring `src/notifications/email/` or the job runner.

## 7. Rollout and rollback
- Ship dark with the flag off. Enable on staging, then 10% of production carts for 3 days, then 50%, then 100%.
- Rollback: turn the flag off. Scheduled rows stay in the table and are not sent while the flag is off; a cleanup marks them `expired` after 48 hours.

## 8. Observability
- Metrics: sequences created, sent by step, stopped by reason, send failures, job duration.
- Alert: any send where an order for that cart or email existed before `sent_at` (post-purchase send) → page the on-call engineer.
- Dashboard for the PRD success measures and guardrails.

## 9. Open questions
None blocking. (Holdout and quiet hours resolved in the PRD.)
