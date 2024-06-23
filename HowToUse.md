## Step.1
**Define the Event**\
The API defines events by extending the `Event` class or `CancellableEvent` class.
Events are cancellable if they inherit from CancellableEvent

#### For example,

Java:
```java
public final class ExampleEvent extends Event {}
```
or
```java
public final class ExampleEvent extends CancellableEvent {}
```
---

Kotlin:
```kt
class ExampleEvent : Event()
```
or
```kt
class ExampleEvent : CancellableEvent()
```
---

## Step.2
**Define Listener Class**\
Child classes inheriting from `Listener` are responsible for handling events, including handlers.

For Example,\





