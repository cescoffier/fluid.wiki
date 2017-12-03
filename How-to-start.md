This guide is a step by step introduction to _Fluid_. As _Fluid_ is not publically available, you first need to compile it.

## Build Fluid

```bash
git clone https://github.com/cescoffier/fluid.git
cd fluid
mvn clean install -DskipTests
```

## Create your first transformation

1. Create a new Maven project (or use your favorite tool)
2. Add the `fluid-framework` dependency

```bash
<dependency>
  <groupId>me.escoffier.fluid</groupId>
  <artifactId>fluid-framework</artifactId>
  <version>THE-VERSION</version>
</dependency>
```

3. Creates a `Main` class like `me.escoffier.fluid.tutorial.Main`, with the following content:

```java
package me.escoffier.fluid.tutorial;
import me.escoffier.fluid.Fluid;

public class Main {

    public static void main(String[] args) {
        Fluid fluid = new Fluid();
        fluid.deploy(MyRandomDataGenerator.class);

        // Avoid the termination of the program
        // won't be used anymore as soon as we use a sink
        Thread.currentThread().join();
    }
}
```

This class it the entry point of our _microservice_. 

4. Creates the `MyRandomDataGenerator` - it's going to be or first Fluid component - with the following content:

```java
package me.escoffier.fluid.tutorial;

import io.reactivex.Flowable;
import me.escoffier.fluid.annotations.Transformation;
import me.escoffier.fluid.constructs.Sink;
import me.escoffier.fluid.constructs.Source;

import java.util.concurrent.TimeUnit;

public class MyRandomDataGenerator {

    @Transformation
    public void generate() {
        Source.fromPayloads(Flowable.interval(1, TimeUnit.SECONDS)
            .map(x -> Math.random()))
            .to(Sink.forEach(System.out::println));
    }

}
```

This method contains a method annotated with `@Transformation` instructing Fluid to execute it. It justs generates `Data` object with a random payload value every second and print them on screen

5. Run this program using you IDE (running `main`) or in your terminal using:

```bash
mvn compile exec:java -Dexec.mainClass="me.escoffier.fluid.tutorial.Main"
```

Hit `CTRL+C` to quit.

## Sending the generated data to Kafka

1. First let's run Kafka. I'm going to use Docker, but choose your favorite approach. In a terminal, run

```bash
docker run -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=localhost --env ADVERTISED_PORT=9092 teivah/kafka
```

2. Add the following dependency to the `pom.xml` file you created:

```xml
<dependency>
  <groupId>me.escoffier.fluid</groupId>
  <artifactId>kafka-connector</artifactId>
  <version>THE-VERSION</version>
</dependency>
```

3. Creates a `src/main/resources/fluid.yaml` file with the following content:

```yaml
# Configure the sources
sources:


# Configure the sinks
sinks:
  random:
      type: kafka
      topic: random-values
      bootstrap.servers: localhost:9092
      key.serializer: org.apache.kafka.common.serialization.StringSerializer
      value.serializer: org.apache.kafka.common.serialization.DoubleSerializer
      acks: 1
```

4. Edit the `MyRandomDataGenerator` class as follows:

```java
package me.escoffier.fluid.tutorial;

import io.reactivex.Flowable;
import me.escoffier.fluid.annotations.Port;
import me.escoffier.fluid.annotations.Transformation;
import me.escoffier.fluid.constructs.Sink;
import me.escoffier.fluid.constructs.Source;

import java.util.concurrent.TimeUnit;

public class MyRandomDataGenerator {

    @Port("random")
    private Sink<Double> sink;

    @Transformation
    public void generate() {
        Source.fromPayloads(Flowable.interval(1, TimeUnit.SECONDS)
            .map(x -> Math.random()))
            .to(sink);
    }
}
```

If you relaunch the program, you can notice that the generated data is not printed anymore on the screen, as they are sent to Kafka

## Consuming data from Kafka

While obviously in real deployment the different component would be distributed, we are going to develop and run our consumer from the same project. This is just for simplicity reasons.

1. Create a new `me.escoffier.fluid.tutorial.MyRandomDataConsumer` class with the following content:

```
package me.escoffier.fluid.tutorial;

import me.escoffier.fluid.annotations.Port;
import me.escoffier.fluid.annotations.Transformation;
import me.escoffier.fluid.constructs.Sink;
import me.escoffier.fluid.constructs.Source;

public class MyRandomDataConsumer {

    @Port("random")
    private Source<Double> source;

    @Transformation
    public void generate() {
        source
            .transformPayload(d -> d * 1000)
            .to(Sink.forEach(System.out::println));
    }

}
```

2. Edit the `fluid.yaml` file with:

```yaml
# Configure the sources
sources:
  random:
      type: kafka
      topic: random-values
      bootstrap.servers: localhost:9092
      key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value.deserializer: org.apache.kafka.common.serialization.DoubleDeserializer
      acks: 1
      group.id: the_group

# Configure the sinks
sinks:
  random:
      type: kafka
      topic: random-values
      bootstrap.servers: localhost:9092
      key.serializer: org.apache.kafka.common.serialization.StringSerializer
      value.serializer: org.apache.kafka.common.serialization.DoubleSerializer
      acks: 1
```

3. Finally, edit the `Main` class with:

```java
package me.escoffier.fluid.tutorial;


import me.escoffier.fluid.Fluid;

public class Main {

    public static void main(String[] args) throws InterruptedException {
        Fluid fluid = new Fluid();
        fluid.deploy(MyRandomDataGenerator.class);
        fluid.deploy(MyRandomDataConsumer.class);
    }
}
```

5. Relaunch the program with:

```bash
mvn clean compile exec:java -Dexec.mainClass="me.escoffier.fluid.tutorial.Main"
```

You should see something like:

```
{"payload":"722.1203285035785","headers":{}}
{"payload":"220.6358245175024","headers":{}}
{"payload":"172.82480865054495","headers":{}}
{"payload":"878.8790827253487","headers":{}}
{"payload":"776.266972240227","headers":{}}
{"payload":"835.684709791786","headers":{}}
{"payload":"332.17702685326003","headers":{}}
{"payload":"226.89856782216523","headers":{}}
```
Hit `CTRL+C` to quit.

That was it... Obviously it's just the beginning.