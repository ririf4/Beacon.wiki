## Step.1
**Define the Event**\
The API defines events by extending the `Event` class or `CancellableEvent` class.

For example,\
Java:
```java
public final class ExampleEvent extends Event {}
```

Kotlin:
```kt
class ExampleEvent : Event()
```

## Step.2
**Define Listener Class**\
Child classes inheriting from `Listener` are responsible for handling events, including handlers.

For Example,\
Java:
```java



