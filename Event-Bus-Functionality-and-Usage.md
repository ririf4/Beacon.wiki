## Overview of the Event Bus

The `EventBus` is the central hub of the `beacon` event system, responsible for managing event registration and processing. It allows for efficient communication between different components of an application by dispatching events to registered handlers. The `EventBus` provides a range of features, including synchronous and asynchronous event processing, returnable events, and advanced configurations such as timeouts and delays.

## Key Features

### 1. Event Registration

The `EventBus` manages the registration of event hooks (handlers). You can register standard event hooks and returnable event hooks using the `registerEventHook()` and `registerReturnableEventHook()` methods, respectively.

### 2. Event Processing

Events can be processed in different ways, including:
- **Synchronous Processing**: Handlers are executed immediately on the calling thread using `postSync()`.
- **Asynchronous Processing**: Handlers are executed on a separate thread using `postAsync()`.

### 3. Returnable Events

Returnable events allow handlers to return values, enabling a request-response pattern. These events are processed with the `postReturnable()` method.

### 4. Advanced Features

- **Timeouts**: Set timeouts for how long a handler can run before being canceled.
- **Delays**: Schedule events to be processed after a specified delay.
- **Priorities**: Control the execution order of handlers by assigning different priority levels.

## Registering Event Handlers

To register an event handler, use the `registerEventHook()` method for standard events or `registerReturnableEventHook()` for returnable events.

### Example of Registering an Event Hook

```java
import net.rk4z.beacon.EventBus;

public class MyEventHandler implements IEventHandler {
    public MyEventHandler() {
        EventBus.registerEventHook(MyEvent.class, new EventHook<>(
            this,
            event -> {
                System.out.println("Handling MyEvent");
            },
            false, // ignoresCondition
            Priority.NORMAL, // Priority level
            () -> true, // condition
            null // timeout
        ));
    }
}
```

## Processing Events

Events can be dispatched and processed using various methods provided by the `EventBus`.

### Synchronous Event Processing

To process events synchronously, use the `postSync()` method:

```java
MyEvent myEvent = new MyEvent("Hello!");
EventBus.postSync(myEvent);
```

This will trigger the registered handlers for `MyEvent` in the current thread.

### Asynchronous Event Processing

To process events asynchronously, use the `postAsync()` method:

```java
EventBus.postAsync(myEvent);
```

This will dispatch the event to be handled on a separate thread, allowing the main thread to continue executing without blocking.

### Delayed Event Processing

You can also delay the processing of an event using `postDelayed()`:

```java
EventBus.postDelayed(myEvent, 5, TimeUnit.SECONDS, EventProcessingType.FullSync);
```

This will delay the processing of `myEvent` by 5 seconds and ensure that all handlers execute synchronously after the delay.

### Event Timeouts

To set a timeout for event processing, use the `postWithTimeout()` method:

```java
EventBus.postWithTimeout(myEvent, 2, TimeUnit.SECONDS, EventProcessingType.Async);
```

If the handlers for `myEvent` take longer than 2 seconds, the processing will be terminated.

## Conclusion

The `EventBus` provides a powerful mechanism for managing events within the `beacon` event system. With features for registration, processing, and advanced configurations, it facilitates efficient communication between components in an application. By leveraging the capabilities of the `EventBus`, developers can create responsive and maintainable event-driven architectures.