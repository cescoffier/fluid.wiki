This page list the different constructs proposes by Fluid.

## Data Stream Constructs

* `mergeWith` - merges one or more data streams with the current stream. All data emitted by the current stream and the given ones are flattened in the resulted stream.
* `concatWith` - concatenates one or more data streams with the current stream. The returns streams emit the `Data` emitted from the current stream, then the next, one after the other, without interleaving them.
* `zipWith` - associated `Data` from the current streams with `Data` conveyed by other streams. The resulting stream emits `Data` containing as payload the combination (`Pai` or `Tuple`). 
* `transform` - transform the incoming `Data`. The returned stream emits `Data` containing as payload the result of the given function.
* `transformPayload` - like `transform` but acts on _payload_
* `transformFlow` - allow manipulating the stream by applying Rx Java 2 operators on it. The passed function gets a `Flowable<Data<T>>` as parameter and returns another `Flowable<Data<?>>`
* `transformPayloadFlow` - like `transformFlow` but acts on _payloads_
* `broadcast` - returns as many streams as indicated by the passed parameter. The incoming `Data` is passed to all these streams. These streams can be retrieved and manipulated using `list.get(x)` with _x_ the index.
* `branch` - splits the current stream based on the passed predicates. Like `broadcast`, it returns a `List` of streams (or a `Pair`)
* `branchOnPayload` - like `branch` but the predicates filters the payload
* `to` - completes the data stream transformation by forwarding the incoming data to a `Sink`.
* `onData` and `payload` - these are not transformation but can be used for tracing or side-effect free code

## Source Constructs

* `Source.from` - Creates a new `Source` from different types.
* `Source.fromPayloads` - Creates a new `Source` from different types. Unlike `from`, this version takes _payload_
* `Source.empty` - Creates an empty source
* `Source.just` - Creates a source emitting a single element
* `Source.failed` - Creates a failing source

In addition, are supported:

* Kafka Source - read data from Kafka
* Vert.x Event Bus Source - read data from the Vert.x event bus

## Sink Constructs

* `Sink.forEach` - consumes the incoming data and calls synchronous method
* `Sink.forEachAsync` - consumes the incoming data and calls an asynchronous computation
* `Sink.list` - returns a `ListSink` storing the incoming data in memory (do not use on unbounded streams)
* `Sink.discard` - returns a sink ignoring the incoming data
* `Sink.fold` - returns a sink applying the passed accumulator method
* `Sink.head` - returns a sink storing the first received value, others are discarded
* `Sink.tail` - returns a sink storing the last received value, others are discarded

In addition, are supported:

* Kafka Sink - write data into Kafka
* Vert.x Event Bus Sink - send or publish data on the Vert.x event bus

