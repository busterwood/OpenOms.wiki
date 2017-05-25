When an [[execution order|execution order]] is traded in the [[EMS|EMS]] a broker order will be created, including details such as:

* executing broker
* executing broker's ID
* who traded it (trader)
* limit price
* currency and settlement currency
* how the order was/is being executed (manual, algo) 
* optional commission amount and type (per share, basis point)
* exchange rate used (for cross currency trades)

Then zero or more [[fills|Fill]] will occur for the broker order.

## Merging

Execution traders may choose to trade several [[execution orders|execution order]] as one broker order, *merging* the [[execution orders|execution order]] together.

Not all [[execution orders|execution order]] can be merged as there might be restrictions on merging, or restrictions on who the [[execution order|execution order]] can be traded with.