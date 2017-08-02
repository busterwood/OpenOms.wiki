Basically the pipeline model, where each stage passes data via a queue to the next stage.
Queues separate (decouple) senders and receivers and allow for flexibility in the number of steps and services.

For example, to send an [[order]] to the OMS (all steps connected via queues):
1. Basic validation checks
2. [[Compliance]] checks
3. Create [[Execution order(s)|Execution order]]
4. Send the [[execution order(s)|Execution order]] to [[EMS]]

Failure at any step would put the [[order]] message on a "trading failure queue" along with the reason for failure.  Once the error has been fixed then the corrected order message would be sent through the same pipeline.

Another example: processing a [[broker order]] coming back from the [[EMS]]:
1. Work out the quantities of each [[fill]] to book to each [[order]]
2. Send [[order]] to the booking system
3. Update any [[reserved position|Compliance]]

Again, failure at any step would put the [[broker order]] message on a "booking failure queue" along with the reason for failure.

## Ids
Ids must be externally defined, i.e. an [[order]] would have an [GUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) that is set before entry into the pipeline.

## Debugging

The problem with queues (and RX streams, and actors, and CSP-like channels) is that it makes debugging *much* harder.  Therefore it is desirable to run the application without queues when debugging.  This can be achieved by a runtime switch (or conditional compilation) that calls the next step on the current thread, rather than adding a message to a queue and handing over consumption of that message to a another thread.

## How to monitor?

Logging, obviously. Logging can be to a file, LogStash, a database, or any combination.

## Services?

Services must be able to be started, stopped and restarted *in any order*.  I want to avoid "you need to restart Y & Z because you restarted X".

## How to view the current state of the orders

Data will be published to a separate cache, e.g. [Redis](https://redis.io/topics/pubsub) or [Azure Redis Cache](https://azure.microsoft.com/en-gb/services/cache/), and the user interface will only show data from this cache.  The use of a cache separates (decouples) the backend services from the user interface(s).