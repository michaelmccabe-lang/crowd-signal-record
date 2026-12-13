# Crowd Signal track record

The public, timestamped record of every Crowd Signal model call.

Crowd Signal is a Crowd Threat product. It sets Crowd Threat's crowdsourced threat data against live Polymarket geopolitical markets and makes a call when the data and the price disagree.

## How this record works

- Each issue's calls are committed here as they are published. The commit time is an independent timestamp: anyone can check that a call existed before its market settled.
- `ledger.json` holds every call with the live Polymarket Yes price when it was made (`yes`), Crowd Signal's own probability of Yes from issue 002 onwards (`model`), the latest price for open calls (`mark`) and the outcome once settled.
- Logged prices, probabilities and calls are never edited. Only `outcome` and `mark` change after a call is made, and the commit history shows every change.

## Scoring

- **Hit rate** and **return on a flat 1-unit stake** for Buy and Lean calls. No Edge calls are logged but not scored.
- **Brier score against the market**: each call's probability is scored against what happened and compared with the market price at the same moment. Positive skill means the data beat the price.
- **Paper pot**: a notional £10,000 pot that stakes £200 on each Buy call and £100 on each Lean call at the logged price plus 1 cent. No money is traded.

The live record is at https://claude.ai/artifact/WAdgZSjnnC9Q9x3zfrNMcJ

## Notice

Threat data, not trading or investment advice. Calls, probabilities, the paper pot and this record are model outputs published for information and research only. They are not a recommendation or invitation to buy, sell or hold any contract. Past results do not predict future results. Prediction markets carry a high risk of loss and may not be legal or available where you live; Polymarket is not available to UK users.

Crowd Threat Limited, registered in England and Wales, company no. 15880372.
