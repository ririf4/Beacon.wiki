## Overview of `IEventHandler`

The `IEventHandler` interface is a critical component of the `beacon` event system. It defines the methods that any class must implement to handle events effectively. By implementing this interface, a class can register itself to listen for events and manage the hierarchical relationships between different event handlers.

## Key Methods

### 1. `handleEvents()`

This method determines whether the handler can process events. By default, it checks if the handler has a parent and calls the parent's `handleEvents()` method recursively. If no parent exists, it returns `true`, allowing the handler to process events.

```java
default boolean handleEvents() {
    IEventHandler parent = parent();
    return parent == null || parent.handleEvents();
}
```

### 2. `parent()`

This method returns the parent handler of the current handler, if one exists. By default, it returns `null`, indicating that the handler has no parent. This allows for creating hierarchical structures of handlers.

```java
default IEventHandler parent() {
    return null;
}
```

### 3. `children()`

This method returns a list of child event handlers. By default, it returns an empty list, meaning the handler has no children. You can override this method if your handler manages other handlers as children.

```java
default List<IEventHandler> children() {
    return List.of();
}
```

### 4. `unregister()`

This method is used to unregister the current handler and all its children. It ensures that all event listeners associated with the handler are removed cleanly.

```java
default void unregister() {
    for (IEventHandler child : children()) {
        child.unregister();
    }
}
```

## Implementing `IEventHandler`

Here’s an example of how to implement the `IEventHandler` interface in a class:

### Kotlin Example

```kotlin
import net.rk4z.beacon.Event
import net.rk4z.beacon.IEventHandler
import net.rk4z.beacon.handler

class MyEvent : Event()

class Main : IEventHandler {
    init {
        // Register the event handler
        handler<MyEvent> { event ->
            println("Handling MyEvent!")
        }
    }
}
```

### Java Example

```java
import net.rk4z.beacon.Event;
import net.rk4z.beacon.IEventHandler;
import static net.rk4z.beacon.javaExtension.HandlerUtil.handler;

public class MyEvent extends Event {}

public class Main implements IEventHandler {
    public Main() {
        // Register the event handler
        handler(this, event -> {
            System.out.println("Handling MyEvent!");
        });
    }
}
```

## Hierarchical Event Handling

The `IEventHandler` interface supports creating hierarchical event handling structures. Parent handlers can control whether their child handlers can process events.

### Example of Parent-Child Relationships

```kotlin
class ParentHandler : IEventHandler {
    override fun handleEvents(): Boolean {
        return true // Only allow child to handle events if some condition is true
    }
}

class ChildHandler(val parent: ParentHandler) : IEventHandler {
    override fun parent(): IEventHandler {
        return parent
    }

    init {
        handler<MyEvent> { event ->
            println("Handling MyEvent in ChildHandler")
        }
    }
}
```

In this example:
- `ChildHandler` defers to `ParentHandler` for event handling, allowing the parent to control whether the child processes events.

## Unregistering Handlers

When the handler is no longer needed, you can call the `unregister()` method to remove it and all its children from the event system.

```java
Main myHandler = new Main();
// Unregister the handler when it's no longer needed
myHandler.unregister();
```

## Conclusion

The `IEventHandler` interface provides a solid foundation for event handling in the `beacon` event system. By implementing its methods, you can create event-driven systems that are hierarchical, conditional, and flexible, making it easy to manage complex interactions between components.