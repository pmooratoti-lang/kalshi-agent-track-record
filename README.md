# Kalshi agent: public seals

This repository is a public, timestamped record of fingerprints of a trading agent's private records
(trade journal, model predictions, account-value history). It contains no trades, balances or personal data.

Each `<env>/seals.csv` line holds a SHA-256 fingerprint of a whole record at that moment. Each record is a
hash chain: every row's fingerprint covers the row before it, so the latest fingerprint commits to all of
its history.

**To check a track record:** obtain the private record files, run `python cli.py verify`, and confirm
that the fingerprints it prints for the rows up to each date appear here, in a commit GitHub received on
or before that date. A match proves those rows were not changed afterwards.

`demo/` is Kalshi's test exchange (placeholder prices; not evidence of profit). `prod/` is real money.
