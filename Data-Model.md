Fluid streams convey `Data`. A `Data` instance encapsulates:

* the `payload` - the body of the incoming message
* headers - a map associated keys to objects

`Data` instances are immutable.

From a `Data` instance, you can retrieve its payload using `payload` and its headers using `get`:

```java
Data<String> data = new Data<>("hello").with("header-name", "header-value");
String hello = data.payload();
String headerValue = data.get("header-name");
Optional<String> value = data.getOpt("may-not-be-there");
```

Stream transformations and manipulations can act on the `Data` objects or on the `payload`. Notice that `payload` transformations discard the headers (meaning that the content is lost).

For example:

```java
source
   .branch(data -> isValid(data);
// ....
```

Or on the `payload`:

```java
source
   .transformPayload(s -> s.toUpperCase())
// ...
```

You can create new instance of `Data` using the regular constructor. You can also creates a new instance from another one such as:

```java
Data<JsonObject> data = new Data<>(new JsonObject().put("message", "welcome"));
// Add a header - create a new instance of Data
Data<JsonObject> d2 = data.with("key", 0);
Data<JsonObject> d3 = d3.with("key2", "hello");
// Remove a header - create a new instance
Data<JsonObject> d4 = d3.without("key2");

// Keep the header, replace the value
Data<String> d5 = d3.with("hello");
```
