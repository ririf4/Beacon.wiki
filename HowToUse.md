# How to use

## Step.1
**Define the Event**
The API defines events by extending the `Event` class or `CancellableEvent` class.

For example,
Java:
```java
public final class ExampleEvent extends Event {}
```

Kotlin:
```kt
class ExampleEvent : Event()
```

