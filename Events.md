## Events 

Events represent significant points in a process modeled by your domain. 

The general information about an event in Its.Cqrs is captured by the `IEvent` interface which defines the following properties:

* AggregateId is a Guid that identifies the aggregate to which the event belongs.

* SequenceNumber is an integer that is the event's position in the aggregate's event stream.

* Timestamp is the time at which the event was originally recorded.

* ETag is a string that can be used for idempotency checks and for uniquely identifying an event. 

To support [event sourcing](http://martinfowler.com/eaaDev/EventSourcing.html), there is an additional interface, `IEvent<T>`, which, builds on `IEvent` by adding an `Update(TAggregate aggregate)` method. When an aggregate is instantiated using its event history, the aggregate instance is passed to each event instance's `Update` method in order of their `SequenceNumber` values. Update is used in this way to build up the aggregate's state. (A common usage pattern is for event class definitions to be nested within the aggregate so that this build-up can access private fields.)  
