# What is Fluid

Fluid is a streaming framework focusing on the building _data transformation pipelines_. It lets you build mediation point or event-based microservices that consumes data from various sources, transform these data (aggregation, computation, extraction...) and forward it. 

Fluid provides a message-transport abstraction to it can handle various message broker and protocol such as Apache Kafka, AMQP 1.0, MQTT, HTTP or WebSockets...

Fluid aims to provide a simple way to develop and deploy this type of application. You code to focuses on the transformation logic. A configuration file describes the binding between the message topic/channel/address/brokers and your _source_ and _sinks_.

![](https://github.com/cescoffier/fluid/raw/master/doc/pictures/fluid-overview.png)

# Objectives

The goal of Fluid is to provide an easy way to implement event-driven microservices and other data transformation applications. You just focus on the transformation / processing code, the _how_ are the messages retrieves and forwarded is managed by Fluid. 

Fluid aims to:

* provide a simple way to develop data transformation code in Java using reactive programming as main development model
* be transport / message technology agnostic
* allow the deployment of data transoformation application in containers and on top of kubernetes.

# Concepts

The main entity in Fluid is the microservice you are building. If we zoom on one, you will get such kind of structure:

![](https://github.com/cescoffier/fluid/raw/master/doc/pictures/fluid-details.png)

On the picture above, we see a couple of _concepts_:

* Sources
* Sinks
* Stream
* Transformation

_Sources_ represents how the items are retrieved. It can be a Kafka topic, a MQTT event stream, a queue from an AMQP broker... Notice that source is an abstraction - your code don't need to know from where the items are coming from.

_Sinks_ represents where the result of the transformation is forwarded. While it can be a message broker or middleware, it can also be actions such as HTTP invocations, database insertions, composing and sending emails...

In your code, you describe your stream transformation. So, how your route(s) to transform the items coming from a set of sources to your sinks. You can compose, aggregate, merge, filter the streams as well as transforming the data itself. 

# Use Cases

Fluid let you implement almost any data transformation application such as:

* event-driven microservices
* IOT gateways
* Analytics pipeline
* Set of transformations feeding a machine learning system

And so on...

# Underlying technologies and architecture

1. Eclipse Vert.x - because of its asynchronous execution model reducing the number of thread required to handle lots of events.
2. Reactive eXtension for Java 2.x - because of its development model natural to manipulate data streams

