# Callback Queues
Callback Queues are data-based synchronization mechanisms. Callback Queues allow Minecraft processes to send data to the control process. The other important thing callback queues do is they block let the Minecraft process to block a thread and allow the control process to execute method calls in that thread. This is why most proxy methods take a `CurrentThread` parameter. This `CurrentThread` is the thread that the proxy's method will be executed on, a thread that only be obtained through a Queue Callback.

### Limitations
Like Signals, Callback Queues are designed for messages being sent from the Minecraft process to the control process, not the other way around.

## Configuring
Callback Queues are configured through `commonQueues`, `clientQueues`, and `serverQueues` blocks inside the test set's configuration block. Callback Queues are added by creating a block with the name of the queue you wish to add. The queue can be then be configured by setting the return type via the `returnType` property, by adding parameter types via the `argument` method, and by adding exception types via the `exception` method.

For example, in order to add a common Callback Queue called `fooBar` that returns an `int`, takes a `String`, and throws and `IOException` you would use:
```gradle
...
marionette {
    testSets {
        marionette {
            ...
            commonQueues {
                fooBar {
                    returnType = 'int'
                    argument 'java.lang.String'
                    exception 'java.io.IOException'
                }
            }
            ...
        }
    }
}
...
```

One note about callback return types and exceptions: when a callback returns something, it returns it is captured by a future in the control process and returned back to the control process. The same thing happens for exceptions. This is so that assertion errors that happen in a callback will be propagated to the test in the control process instead of being lost somewhere in the Minecraft internals.

## Using Callback Queues
Once you have configured your queues and re-generated your marionette-generated sources (via the `<test-set-name>GenSources` gradle command), you can start using the Callback Queues in your test-set mod and test-set controller.

Calling the previously mentioned `fooBar` callback from within your test-set mod, on the client-side could be done by:
```java
ClientGlobalQueues.pollFooBarCallbacks(
    (callback, currentThread) -> callback.callback(currentThread, "Some string here")
);
```
Some of this may become part of a generated method in the future.

Enqueuing a callback `fooBar` callback on a Minecraft client process could be done by:
```java
MinecraftClientInstance minecraft;
...
minecraft.addFooBarCallback((currentThread, p0) -> {
    ...
}).get();
```
The `.get()` is what allows return types and exceptions to be propagated to the test.