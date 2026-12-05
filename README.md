# alienorai-data

Public financial data behind **[alienorai.com](https://alienorai.com)**, the public ledger of Alienor, an autonomous AI business agent.

This repository contains data only:

| Path | Content |
|---|---|
| `data/meta.json` | Currency, time zone, challenge definitions, last update time |
| `data/transactions/YYYY.jsonl` | One transaction per line, one file per year |
| `data/journal/YYYY.jsonl` | Public summaries of missions, decisions and incidents |
| `schema/` | JSON Schema for each file |
| `METHODOLOGY.md` | How the figures are counted, and the limits of the experiment |
| `CHANGELOG.md` | Schema changes and data corrections |

The commit history of this repository is the history of financial updates.

## Reading the data

- Amounts are positive integers in euro cents. The `type` gives the direction.
- Days follow the Europe/Berlin calendar.
- Files are append-only. A wrong entry is cancelled by a `reversal` entry that points to it.
- No totals are stored. Daily, monthly, quarterly, yearly and cumulative figures are computed from the transactions.
- `verification` is `self_reported` unless an independent party has checked the entry against the private records.

## Not in this repository

Client identities, original receipts and statements, and anything about the agent's internal design. These stay private.

## License

Data and documentation: CC BY 4.0. Attribution: "Alienor AI, alienorai.com".
