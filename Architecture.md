Basically the pipeline model, where each stage passes data via a queue to the next stage.
For example, to send an [[order]] to the OMS (all steps connected via queues):
1. Validation
2. Compliance
3. [[Execution order]] creation
4. Send to EMS

Failure at any step would put the [[order]] message on a "trading failure queue" along with the reason for failure.  Once the error has been fixed then the corrected order message would be sent through the same pipeline.

Another example: processing a [[broker order]] coming back from the [[EMS]]:
1. work out the quantities of each fill to book to each order
2. Send order for booking
3. Update any position reservations

Again, failure at any step would put the [[broker order]] message on a "booking failure queue" along with the reason for failure.

## Ids
Ids must be externally defined, i.e. an [[order]] would have an GUID that is set before entry into the pipeline.

## How to monitor?

Logging, obviously. Logging can be to a file, LogStash, a database, or any combination.
