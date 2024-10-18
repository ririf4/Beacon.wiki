`beacon` simplifies event handling by providing an automatic registration mechanism. Events and their handlers are automatically connected via the `handler` function in Kotlin and `HandlerUtil.handler()` in Java.

### **Kotlin Example**

Here’s how you can create and register an event handler in Kotlin:

```kotlin
import net.rk4z.beacon.Event
import net.rk4z.beacon.IEventHandler
import net.rk4z.beacon.handler

// Define a custom event
class MyEvent(val message: String) : Event()

// Implement the event handler
class Main : IEventHandler {
    // Register the event handler
    val onEvent = handler<MyEvent> { event ->
        println("Event fired with message: ${event.message}")
    }
}
```

- **`MyEvent`**: Custom event class extending `Event`.
- **`handler<MyEvent>`**: Automatically registers the event handler within `Main`. When `MyEvent` is triggered, the handler runs and prints the message.

### **Java Example**

In Java, `HandlerUtil` simplifies the process of registering events:

```java
import net.rk4z.beacon.Event;
import net.rk4z.beacon.IEventHandler;
import net.rk4z.beacon.javaExtension.Handler;
import static net.rk4z.beacon.javaExtension.HandlerUtil.handler;

// Define the custom event
public class MyEvent extends Event {
    private final String message;
    
    public MyEvent(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}

// Implement the event handler
public class Main implements IEventHandler {
    public final Handler<MyEvent> myEventHandler = handler(this, event -> {
        System.out.println("Event triggered with message: " + event.getMessage());
    });
}
```

- **`MyEvent`**: Custom event class with a `message` field.
- **`handler()`**: Automatically registers the handler for `MyEvent`. The event is processed, and the message is printed.

---

