# What is Fluid

Fluid is a streaming framework focusing on the building _data transformation pipelines_. It lets you build mediation point or event-based microservices that consumes data from various sources, transform these data (aggregation, computation, extraction...) and forward it. 

Fluid provides a message-transport abstraction to it can handle various message broker and protocol such as Apache Kafka, AMQP 1.0, MQTT, HTTP or WebSockets...

Fluid aims to provide a simple way to develop and deploy this type of application. You code to focuses on the transformation logic. A configuration file describes the binding between the message topic/channel/address/brokers and your _source_ and _sinks_.

Fluid aims to be container and kubernetes-native.

TODO Image

# Concepts

* Sources
* Sinks
* Stream
* Transformation

# Underlying technologies and architecture

1. Vert.x
2. Fluid API is based on Reactive eXtension for Java 2.x. 
