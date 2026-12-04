# Example: checkout recovery

A fictional online homeware store, **Fernleaf Home**, wants to win back shoppers who reach checkout, type their email address, and leave without buying. This folder shows three of the templates filled in for that feature.

The v1 rules that shape it:

- **Email first.** No SMS or push in v1.
- **Stop after purchase.** The moment the shopper buys, every pending reminder stops.
- **No discounts in v1.** Reminders never contain a code or a price cut.

People, company and numbers are invented for illustration.

| File | Template |
| --- | --- |
| [living-prd.md](living-prd.md) | [living-prd](../../templates/living-prd.md) |
| [decision-no-discounts-in-v1.md](decision-no-discounts-in-v1.md) | [decision-record](../../templates/decision-record.md) |
| [technical-spec.md](technical-spec.md) | [technical-spec](../../templates/technical-spec.md) |

## What to notice

- The PRD's out-of-scope list names the tempting extras (SMS, discounts, recommendations), so an agent has no gap to fill.
- The decision record ends with rules a reviewer can check in a diff, such as "no discount fields, even unused".
- The spec's acceptance criteria describe behaviour, not implementation, and the constraints point at a real file to copy.
