Basically the pipeline model, where each stage passes data via a queue to the next stage, for example, to send an [order] to the OMS:

Order message processing (all connected via queues)
1. Validation
2. Compliance
3. Execution order creation
4. Send to EMS

Failure at any step would put the order message on a "failure queue" along with the reason for failure.  Once the error has been fixed then the corrected order message would be sent through the same pipeline.

## Ids
Ids must be externally defined, i.e. an [order] would have an GUID that is set before entry into the pipeline.

## How to monitor?

Logging, obviously. Logging can be to a file, LogStash, a database, or any combination.
