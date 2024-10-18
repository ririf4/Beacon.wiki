## Introduction

The `beacon` event system is a robust framework designed for managing events in Minecraft plugins and applications. It provides a comprehensive solution for event-driven programming, enabling developers to define, register, and process events seamlessly. This system is compatible with both Kotlin and Java, making it accessible to a wide range of developers.

## Key Features

- **Automatic Event Registration**: Simplifies the process of connecting events and handlers without manual registration.
- **Customizable Conditions and Priorities**: Offers flexibility in how and when event handlers execute.
- **Support for Returnable Events**: Allows handlers to return values, facilitating interaction between components.
- **Java and Kotlin Compatibility**: Provides utilities that cater to both programming languages.

## Basic Structure

The core components of the `beacon` event system include:

1. **Event**: A base class from which all custom events should inherit. It represents occurrences that can trigger handlers.
2. **EventBus**: The central hub for managing event registration and processing. It is responsible for dispatching events to registered handlers.
3. **IEventHandler**: An interface that any class must implement to handle events. It provides methods for registering, handling, and unregistering events.

---

## Example of Usage

### Kotlin Example

```kotlin
import net.rk4z.beacon.Event
import net.rk4z.beacon.IEventHandler
import net.rk4z.beacon.handler

// Custom event definition
class MyEvent(val message: String) : Event()

// Implementing the event handler
class Main : IEventHandler {
    val onEvent = handler<MyEvent> { event ->
        println("Event fired with message: ${event.message}")
    }
}
```

### Java Example

```java
import net.rk4z.beacon.Event;
import net.rk4z.beacon.IEventHandler;
import net.rk4z.beacon.javaExtension.Handler;
import static net.rk4z.beacon.javaExtension.HandlerUtil.handler;

// Custom event definition
public class MyEvent extends Event {
    private final String message;

    public MyEvent(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}

// Implementing the event handler
public class Main implements IEventHandler {
    public final Handler<MyEvent> myEventHandler = handler(this, event -> {
        System.out.println("Event triggered with message: " + event.getMessage());
    });
}
```

---

## Conclusion

The `beacon` event system simplifies event management, offering powerful features for both Kotlin and Java developers. By providing automatic registration and flexible configuration options, it enables developers to build robust event-driven architectures easily.