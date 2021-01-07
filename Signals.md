# Signals
Signals are data-less synchronization mechanisms between the Minecraft processes and the control process. You might, for example, want a signal that tells the control process when a Minecraft client has finished initializing and can connect to a server.

Signals are broken up into three groups: common, client, and server. In general, the signal mechanisms are split into client and server groups, with common signals existing in both the client and server systems.

There are three different types of signals: one-shot, reusable, and repeated. All signals are initialized in an un-signaled state. One-shot signals can only be called once. When in a signaled state, one-shot signals will automatically call any new listeners added to them. Reusable signals can be signaled multiple times, but listeners must be re-registered for every new signal. Repeated signals will signal all listeners every time the signal is called, without any need for listener re-registration.

### Limitations
Currently, signals can only be sent from Minecraft processes to the control process. In order for the control process to send signals to the Minecraft processes, the control process must call Java RMI proxy methods directly on Minecraft proxy objects.

## Configuring
Signals are configured as a part of their test set in the `build.gradle` file. Inside a test set's configuration block, there is a `commonSignals` block containing configuration for all common signals, a `clientSignals` block for client-only signals, and a `serverSignals` block for server-only signals. Signals are added to these blocks using the `oneShot('...')`, `reusable('...')`, and `repeated('...')` functions for one-shot, reusable, and repeated signals respectively.

In order to add a `serverStarted` one-shot signal to the server and a `titleScreen` reusable signal to the client, you could use:
```gradle
...
marionette {
    ...
    testSets {
        marionette {
            clientSignals {
                reusable('titleScreen')
            }
            serverSignals {
                oneShot('serverStarted')
            }
        }
    }
}
...
```

## Using Signals
On the Minecraft-side, signals can be called using the `ClientGlobalSignals` and `ServerGlobalSignals` classes. Calling the `serverStarted` signal on the server side is as simple as:
```java
ServerGlobalSignals.signalServerStarted();
```

On the control process side, signals can be listened for using the `MinecraftClientInstance` or `MinecraftServerInstance` used to run the given Minecraft instance. Waiting on the `serverStarted` signal is as simple as:
```java
MinecraftServerInstance minecraft;
...
minecraft.createServerStartedFuture().get();
```