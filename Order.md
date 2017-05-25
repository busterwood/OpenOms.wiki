A user will decided to trade a financial instrument (market), which includes details such as:

* What to trade (how much of the financial instrument, in what currency)
* What to trade for (where to book the trade, can be split in many ways)
* Price limit (optional)
* Order duration (good-for-the-day, good-till-cancelled)
* Reason for the order (transfers, close out, etc)
* Who made the investment decision
* Who entered the trade (not the same as who decided to trade)
* Special instructions for IPOs
* [Pari-Passu](https://en.wikipedia.org/wiki/Pari_passu) trading instructions, i.e. mirror trades
* Free text instructions to be passed to the EMS

For Hedge Funds you may also want:
* who the prime broker *custodian* is to be (e.g. Goldmans, Morgan Stanley)
* who the prime broker *booking account* is to be (e.g. Goldmans, Morgan Stanley)
* who to settle with (e.g. JPM, Credit Suisse)

Note that an order may be Good-till-cancelled and a number of [[execution orders|Execution order]] created, each one Good-for-the-day, by an automated Start-of-day and End-of-day processing.

## Compliance

Orders are often checked to ensure the trading rules are adhered to, for example some funds cannot trade specific securities, or short selling is not allowed, or stock must be located before short selling is allowed.

Additionally, sometimes the new trade position must be pre-approved, e.g. the position is *reserved* before trading.