### 2. `IEventHandler` Interface (Event Handler)

The `IEventHandler` interface is a crucial part of the `beacon` event system. It defines the core methods that any class must implement to handle events. By implementing this interface, a class can register itself to listen for events, process them, and manage hierarchical relationships between different event handlers.

This section covers how to implement the `IEventHandler` interface, its key methods, and how to use it effectively to handle events within the `beacon` system.

#### **Purpose of `IEventHandler`**
The `IEventHandler` interface acts as a contract for any class that wants to process events. It provides methods to:
- Register event handlers
- Define parent-child relationships between handlers
- Handle events conditionally
- Unregister handlers

By implementing `IEventHandler`, you gain access to the tools needed to listen for and process events within the `EventBus`.

#### **Key Methods of `IEventHandler`**
Here are the main methods defined in the `IEventHandler` interface:

```java
public interface IEventHandler {
    
    // Determines if events should be handled
    default boolean handleEvents() {
        IEventHandler parent = parent();
        return parent == null || parent.handleEvents();
    }

    // Returns the parent event handler, if one exists
    default IEventHandler parent() {
        return null;
    }

    // Returns a list of child event handlers
    default List<IEventHandler> children() {
        return List.of();
    }

    // Unregisters this event handler and its children
    default void unregister() {
        for (IEventHandler child : children()) {
            child.unregister();
        }
    }
}
```

Let's break down each of these methods:

#### **1. `handleEvents()`**
This method is called to determine if the handler should process events. It defaults to checking if the handler has a parent. If a parent exists, the parent's `handleEvents()` method is called recursively. If no parent exists, it assumes the handler is ready to process events.

- **Usage**: This method is useful when a handler is part of a hierarchical structure, allowing the parent handler to control whether its children can process events.

```java
default boolean handleEvents() {
    IEventHandler parent = parent();
    return parent == null || parent.handleEvents();
}
```

- **Example**: You might override this method if you want a handler to only process events under specific conditions, like being in a specific state.

#### **2. `parent()`**
This method returns the parent handler if one exists. By default, it returns `null`, meaning that the handler has no parent. This is useful when organizing handlers into a hierarchy where some handlers may depend on others.

- **Usage**: When you want to create a parent-child relationship between handlers, you would override this method to return the parent handler.

```java
default IEventHandler parent() {
    return null;
}
```

- **Example**: You could implement this method to return a reference to another handler, effectively creating a chain or tree of handlers.

#### **3. `children()`**
This method returns a list of child event handlers. By default, it returns an empty list, indicating that the handler has no children. You can override this method if your handler manages other handlers as children.

- **Usage**: This method is typically used in complex systems where multiple handlers are organized in a parent-child hierarchy.

```java
default List<IEventHandler> children() {
    return List.of();
}
```

- **Example**: If a handler controls several sub-handlers, you can override this method to return a list of those sub-handlers.

#### **4. `unregister()`**
This method is used to unregister the current handler and any of its children. It calls the `unregister()` method recursively on all child handlers to ensure that all event listeners associated with the current handler are unregistered.

- **Usage**: Use this method to cleanly remove handlers from the system, especially when dealing with a hierarchy of handlers.

```java
default void unregister() {
    for (IEventHandler child : children()) {
        child.unregister();
    }
}
```

- **Example**: You could call this method to remove an event handler and all its sub-handlers when they are no longer needed.

#### **Implementing `IEventHandler`**
Now that we've covered the key methods, let's look at how to implement `IEventHandler` in a class.

```kotlin
class MyEventHandler : IEventHandler {
    
    init {
        // Register an event handler using the beacon handler function
        handler<MyEvent> { event ->
            println("Handling MyEvent: ${event.message}")
        }
    }
    
    // Optional: Define a parent handler if needed
    override fun parent(): IEventHandler? {
        return null
    }
    
    // Optional: Define child handlers if needed
    override fun children(): List<IEventHandler> {
        return listOf() // Return child handlers here
    }
}
```

In this example:
- `MyEventHandler` implements `IEventHandler` to handle `MyEvent`.
- The `handler()` function registers an event handler that listens for `MyEvent` and prints a message when it’s triggered.
- You can also override `parent()` and `children()` if needed, though in this case, they return `null` and an empty list respectively.

#### **Using Parent-Child Relationships**
One of the powerful features of `IEventHandler` is the ability to define parent-child relationships between handlers. This allows you to create hierarchical event handling structures where parent handlers can control their children's ability to process events.

For example:

```kotlin
class ParentHandler : IEventHandler {
    override fun handleEvents(): Boolean {
        // Only handle events if some condition is true
        return true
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

In this case, `ChildHandler` defers to `ParentHandler` for event handling, allowing the parent to control whether the child should process events.

#### **Unregistering Handlers**
When you're done with a handler and want to ensure that it no longer processes events, you can call `unregister()` on the handler. If the handler has children, they will also be unregistered recursively.

```kotlin
val myHandler = MyEventHandler()
// Unregister the handler when it's no longer needed
myHandler.unregister()
```

This ensures that all associated event listeners are cleanly removed, avoiding memory leaks or unexpected behavior.

---

### **Summary**
The `IEventHandler` interface provides a solid foundation for event handling in the `beacon` system. By implementing its methods, you can create event-driven systems that are hierarchical, conditional, and flexible. Whether you need simple event listeners or complex parent-child handler relationships, `IEventHandler` equips you with the necessary tools to manage events efficiently.