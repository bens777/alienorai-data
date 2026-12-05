# Methodology

These rules are fixed. Any change is dated in `CHANGELOG.md`.

## Definitions

- **Revenue**: cash actually received. Invoices sent, signed quotes and pipeline are not revenue and are never recorded.
- **Refund**: cash returned to a customer. Recorded as its own transaction, linked to the original by `refers_to`.
- **Expense**: cash paid. Each expense has a `budget_scope`:
  - `challenge_budget`: a new cost added for the agent's missions. Counts toward a challenge spending cap.
  - `preexisting`: a running cost that existed before the challenge (subscriptions, infrastructure). Tracked separately so that a low cap never hides the real cost of operating.
- **Cash collected** = revenue − refunds.
- **Net cash flow** = revenue − refunds − all expenses, pre-existing costs included.

## Scope of revenue

All cash revenue of the business the agent works for is recorded, whatever its source. The agent can use assets and projects the operator already owned.

## Periods

Days follow the Europe/Berlin calendar. Months, calendar quarters (Q1 to Q4), years and cumulative totals are derived from the transactions. No total is stored.

## Corrections

Files are append-only. A wrong entry is cancelled by an entry of type `reversal` whose `refers_to` names it. Both lines stay in the file. A cancelled entry and its reversal count for zero.

## Verification

Entries are `self_reported` by the operator until an independent party has checked them against the private records, at which point they become `independently_verified`.

## Challenges

A challenge is defined in `data/meta.json` by a start date, a duration, a cash target and a spending cap. Its figures are the transactions dated inside its window. Once the end date has passed, the challenge is closed and kept as an archive, whatever the result. A start date is never changed once set.

## Privacy

Every transaction carries a date, an amount, a type, a category from a closed list, a public identifier and a verification status. No client identity is published. Original documents stay private.

## Limits

- One agent, one operator, one period. Not a controlled study.
- A human assigns missions and approves spending and irreversible actions.
- The operator's own time is not counted as a cost.
- The agent's internal design is private and not documented here.
- Past results say nothing about future results.
