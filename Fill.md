When [[broker orders|broker order]] are executed one or more fills will be created, where each fill includes:

* price
* quantity
* the counterparty it was traded with
* external broker's ID for the fill
* optional execution venue
* optional indication of market liquidity (added, removed, auction)
* optional information from the broker (free text)

Fills are typically communicated automatically via FIX messages, although fill could be manually entered for [[paper tickets|paper ticket]]

## Fill lifecycle

Fills can be:
* new
* replaced (amended)
* cancelled

Note that fills can still be amended *after* the [[broker order]] has been fully filled.