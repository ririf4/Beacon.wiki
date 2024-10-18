### 3. `EventBus` Overview (Event Bus)

The `EventBus` is the core component of the `beacon` event system. It handles the registration, management, and processing of events and their handlers. The `EventBus` provides a centralized way to manage all event-related operations, including posting events, handling events asynchronously or synchronously, and managing event handlers' registration and unregistration.

In this section, we will cover:
- **How to register events and handlers**
- **Processing events synchronously and asynchronously**
- **Advanced event handling with timeouts, delays, and priorities**
- **Shutting down the `EventBus` cleanly**

---

### **Key Features of `EventBus`**

- **Event Registration**: Register event hooks (handlers) to listen for specific events.
- **Event Processing**: Process events in synchronous or asynchronous modes.
- **Returnable Events**: Handle events that return values (useful for request-response patterns).
- **Flexible Timing**: Delay event processing, set timeouts for event execution, and manage priority-based execution.
- **Lifecycle Management**: Clean initialization and shutdown of the event system.

---

### **1. Event Registration**

The primary responsibility of the `EventBus` is to manage the registration of events and their corresponding handlers. Handlers are registered through event hooks (`EventHook` for standard events, `ReturnableEventHook` for returnable events).

#### **Registering a Standard Event Hook**

To register an event handler, you use the `registerEventHook()` method. It takes the class of the event and an `EventHook` object that defines the handler's logic.

```kotlin
EventBus.registerEventHook(
    MyEvent::class.java,
    EventHook(
        instance = myEventHandler,    // The event handler instance
        handler = { event -> 
            println("Handling MyEvent: ${event.message}")
        },
        ignoresCondition = false,    // Should this handler ignore any conditions?
        priority = Priority.NORMAL,  // Priority level for execution
        condition = { true },        // Condition for handler execution
        timeout = null               // Optional timeout for the handler
    )
)
```

This registers `myEventHandler` to listen for `MyEvent`. When `MyEvent` is posted, this handler will execute based on the provided conditions and priority.

#### **Registering a Returnable Event Hook**

For events that return a value, you use `registerReturnableEventHook()`. These events are designed to produce a result that other parts of the system may depend on.

```kotlin
EventBus.registerReturnableEventHook(
    MyReturnableEvent::class.java,
    ReturnableEventHook(
        instance = myReturnableHandler, 
        handler = { event -> 
            return "Result from MyReturnableEvent"
        },
        ignoresCondition = false,
        priority = Priority.NORMAL,
        condition = { true },
        timeout = null
    )
)
```

Here, `myReturnableHandler` is registered to handle `MyReturnableEvent` and return a result when the event is processed.

---

### **2. Processing Events**

Once events and handlers are registered, you can process events using the `postSync()`, `postAsync()`, and other methods provided by `EventBus`.

#### **Synchronous Event Processing (`postSync()`)**

In synchronous processing, the event is dispatched and processed immediately on the calling thread. All registered handlers are executed in the order of their priority.

```kotlin
EventBus.postSync(MyEvent("Hello, synchronous world!"))
```

This processes the `MyEvent` in the current thread, ensuring that all handlers complete their execution before the flow continues.

#### **Asynchronous Event Processing (`postAsync()`)**

For non-blocking event handling, you can process events asynchronously. In this mode, the event is dispatched to a separate thread, allowing the main thread to continue executing.

```kotlin
EventBus.postAsync(MyEvent("Hello, async world!"))
```

This schedules `MyEvent` to be handled on a separate thread, ensuring that the main thread is not blocked by any long-running operations in the event handlers.

---

### **3. Advanced Event Processing**

#### **Event Delays (`postDelayed()`)**

You can delay the execution of an event using the `postDelayed()` method. This is useful when you need an event to be processed after a certain time has passed.

```kotlin
EventBus.postDelayed(MyEvent("Delayed event"), 5, TimeUnit.SECONDS, EventProcessingType.FullSync)
```

This delays the processing of `MyEvent` by 5 seconds and ensures that all handlers are executed synchronously after the delay.

#### **Event Timeouts (`postWithTimeout()`)**

Timeouts can be applied to event handlers to ensure that they do not run indefinitely. If the handler takes longer than the specified timeout, it will be canceled, and an error will be logged.

```kotlin
EventBus.postWithTimeout(MyEvent("Timeout event"), 2, TimeUnit.SECONDS, EventProcessingType.FullSync)
```

In this example, if the handlers for `MyEvent` take longer than 2 seconds, they will be stopped, and the event processing will be terminated.

#### **Handling Events with Callbacks (`postWithCallback()`)**

You can also attach a callback to an event that will be executed once the event processing is complete. This is useful when you need to perform additional logic after the event has been handled.

```kotlin
EventBus.postWithCallback(
    MyEvent("Event with callback"), 
    { event -> println("Callback after event processing") },
    delay = null,  // Optional delay before executing the callback
    processingType = EventProcessingType.FullSync
)
```

In this example, the event is processed, and once it completes, the callback prints a message to the console.

---

### **4. Event Priorities**

Handlers can be registered with different priority levels to control the order in which they are executed. `Priority` enum values include:
- **LOWEST**: Handlers with the lowest priority.
- **LOW**: Handlers with low priority.
- **NORMAL**: Default priority level.
- **HIGH**: Handlers with high priority.
- **HIGHEST**: Handlers with the highest priority.

Handlers with higher priorities are executed before those with lower priorities.

```kotlin
EventBus.registerEventHook(
    MyEvent::class.java,
    EventHook(
        instance = myHandler,
        handler = { event -> println("Handling high-priority event") },
        ignoresCondition = false,
        priority = Priority.HIGH,
        condition = { true },
        timeout = null
    )
)
```

---

### **5. Initializing and Shutting Down `EventBus`**

#### **Initialization (`initialize()`)**

The `EventBus` must be initialized before any events can be processed. Initialization involves setting up the asynchronous executor service and optionally scanning for event handlers in specified packages.

```kotlin
EventBus.initialize("your.package.name")
```

This sets up the `EventBus` and prepares it to register and process events.

#### **Shutting Down (`shutdown()`)**

When your application is closing or you no longer need to process events, it’s important to shut down the `EventBus` to release resources and terminate any running tasks.

```kotlin
EventBus.shutdown()
```

This ensures that all event handlers are properly unregistered, and any ongoing event processing is stopped cleanly.
(In fact, the shutdown process is automatic.)

---

### **Summary**

The `EventBus` in the `beacon` event system provides a powerful, centralized way to manage events. Whether you need synchronous or asynchronous processing, delayed events, or returnable event hooks, the `EventBus` has the tools you need to implement a flexible event-driven architecture. With support for conditions, priorities, and timeouts, the `EventBus` offers fine-grained control over event processing, making it ideal for complex applications and plugins.