An execution order is much like an [order](Order) but may come with additional instructions, for example:

* can it be merged/crossed/merged in the EMS
* a specific trading desk
* a specific *execution* trader
* a list of counterparties that the order can be traded with
* a list of counterparties that the order *cannot* be traded with
* the EMS to use
* the type of product to trade, e.g. vanilla, TRS, CFD
* settlement date and currency
* additional information to be sent to the broker
* duration of the order (Good-for-day, Good-till-cancelled)

Note that an [order](Order) may be Good-till-cancelled and a number of execution orders created, each one Good-for-the-day,  by an automated Start-of-day and End-of-day processing.
