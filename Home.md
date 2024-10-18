### 1. Overview of `beacon` Event System

The `beacon` event system provides a powerful and flexible framework for managing events in your Minecraft plugins or applications. It allows developers to define, register, and process events, both synchronously and asynchronously, with fine-grained control over event handling. With features such as conditional execution, priorities, and returnable events, `beacon` offers a comprehensive solution for building robust event-driven architectures.

#### **Key Features:**
- **Event Registration**: Easily register event handlers with customizable conditions, priorities, and timeouts.
- **Event Processing**: Process events either synchronously or asynchronously based on your application’s needs.
- **Returnable Events**: Handle events that produce results, allowing for interaction between events and return values.
- **Flexible Event Handling**: Define parent-child relationships for event handlers, enabling complex hierarchies of event listeners.
- **Java Compatibility**: Offers easy-to-use utilities for Java developers to leverage the full power of the `beacon` system.

#### **How `beacon` Works:**
At the core of `beacon` are three main components:
1. **Event**: A base class that all custom events extend. It represents a generic action or occurrence in your system.
2. **EventBus**: The central hub that manages the registration and processing of events. All event hooks are registered through this class, and it handles dispatching events to the appropriate handlers.
3. **IEventHandler**: An interface that must be implemented by any class that wishes to handle events. It provides methods for registering, handling, and unregistering events.

#### **Basic Example:**
Here's a simple example that shows how to register an event and process it using the `beacon` event system.

```kotlin
// Step 1: Define a custom event by extending the base Event class
class CustomEvent(val message: String) : Event()

// Step 2: Implement the IEventHandler interface in a class
class CustomEventHandler : IEventHandler {
    init {
        // Step 3: Register the event handler
        handler<CustomEvent> { event ->
            println("Handling custom event with message: ${event.message}")
        }
    }
}

// Step 4: Initialize the EventBus and post the event
fun main() {
    EventBus.initialize("your.package.name")
    
    // Create a new event handler
    CustomEventHandler()

    // Post the event
    EventBus.postSync(CustomEvent("Hello, world!"))
}
```

In this example:
- We define a `CustomEvent` that extends the base `Event` class.
- The `CustomEventHandler` class implements `IEventHandler` and registers the `handler` to listen for `CustomEvent`.
- Finally, we initialize the `EventBus`, create the event handler, and post the event to trigger the handler.

#### **Event Processing Options:**
- **Synchronous Processing**: Events can be processed on the main thread using `postSync()`, ensuring handlers are executed in sequence.
- **Asynchronous Processing**: Events can be dispatched asynchronously using `postAsync()`, allowing for non-blocking event handling.

#### **Advanced Features:**
- **Event Prioritization**: Events can be assigned different priorities (`LOW`, `NORMAL`, `HIGH`, etc.) to control the order in which handlers are executed.
- **Conditional Execution**: Event handlers can be registered with conditions that must be met before the handler is executed.
- **Returnable Events**: Some events may return values. These can be handled using `ReturnableHandler` and `postReturnable()`.

#### **Who Should Use `beacon`?**
- **Minecraft Plugin Developers**: Ideal for Bukkit/Spigot developers looking for a flexible event-handling system.
- **Event-Driven Application Developers**: Any project that requires complex event dispatching and handling can benefit from `beacon`.
(Originally developed by me for use in MinecraftPlugin and mods. It is inspired by [LiquidBounce](https://github.com/CCBlueX/LiquidBounce).)

This event system offers a solid foundation for building responsive, maintainable, and scalable applications that rely on event-driven architecture.

---

In the next sections, we will dive deeper into each component of the `beacon` system, providing detailed documentation for the classes, methods, and use cases available.