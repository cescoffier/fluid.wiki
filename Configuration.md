Fluid configuration is based on a [YAML file](https://en.wikipedia.org/wiki/YAML).

## Configuration example

The configuration defines the _sources_ and _sinks_ that your application is using:

```yaml
# Configure the sources
sources:
   sensor:
      type: kafka
      topic: sensor
      bootstrap.servers: localhost:9092
      key.serializer: org.apache.kafka.common.serialization.StringSerializer
      key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value.serializer: io.vertx.kafka.client.serialization.JsonObjectSerializer
      value.deserializer: io.vertx.kafka.client.serialization.JsonObjectDeserializer
      acks: 1
      group.id: the_group

   average:
      type: kafka
      topic: average
      bootstrap.servers: localhost:9092
      group.id: the_group
      key.serializer: org.apache.kafka.common.serialization.StringSerializer
      key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value.serializer:  org.apache.kafka.common.serialization.DoubleSerializer
      value.deserializer: org.apache.kafka.common.serialization.DoubleDeserializer

# Configure the sinks
sinks:
  sensor:
      type: kafka
      topic: sensor
      group.id: the_group
      bootstrap.servers: localhost:9092
      key.serializer: org.apache.kafka.common.serialization.StringSerializer
      key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value.serializer: io.vertx.kafka.client.serialization.JsonObjectSerializer
      value.deserializer: io.vertx.kafka.client.serialization.JsonObjectDeserializer
      client.id: the_client
      acks: 1

  average:
     type: kafka
     topic: average
     bootstrap.servers: localhost:9092
     key.serializer: org.apache.kafka.common.serialization.StringSerializer
     key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
     value.serializer:  org.apache.kafka.common.serialization.DoubleSerializer
     value.deserializer: org.apache.kafka.common.serialization.DoubleDeserializer
     client.id: the_client
     group.id: the_group

  eb-average:
      type: eventbus
      address: average
```

Each _source_ and _sink_ define a `type` indicating the type of broker/transport and their configuration.

## Configuration location

By default, Fluid searches its configuration in its classpath (`fluid.yaml` or `fluid.yml`). If the `fluid-config` system property is set, this (file) path is used instead. If the `FLUID_CONFIG` environment variable is set, thie (file) path is used.

The search order is the following (and stops at the first match):

* `fluid-config` system property
* `FLUID_CONFIG` env variable
* `fluid.yml` in the classpath
* `fluid.yaml` in the classpath
