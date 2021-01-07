# Welcome to the marionette-gradle wiki!

This is the wiki dedicated to the Marionette Minecraft Integration Test framework.

## About Marionette Gradle
Marionette-gradle is a gradle plugin that handles both the running of your Minecraft integration tests and the generation of the glue code that allow the different processes in your integration tests to communicate with each other.

## Using Marionette Gradle
**As marionette-gradle is still not yet released**, you must download the marionette-gradle and [marionette-rt](https://github.com/Kneelawk/marionette-rt) repositories and install them to your local maven repository before you can use them in your gradle projects. Note that marionette-gradle depends on marionette-rt, meaning that mareionette-rt must be built and installed before marionette-gradle will be able to build.

### Post Release
Once marionette-gradle is released, you will have to add my maven repository `https://dl.bintray.com/kneelawk/maven` to your `settings.gradle`'s `pluginManagement.repositories` block as a `maven` repository:
```gradle
// settings.gradle
pluginManagement {
    repositories {
        ...
        maven {
            name = 'kneelawk maven'
            url = 'https://dl.bintray.com/kneelawk/maven'
        }
    }
}
```
while also enabling the plugin in your project's `build.gradle` file and adding the maven repository to your project's regular repositories as well:
```gradle
// build.gradle
plugins {
    ...
    id 'com.kneelawk.marionette-gradle' version '<marionette-version>'
}
...
repositories {
    ...
    maven {
        name = 'kneelawk maven'
        url = 'https://dl.bintray.com/kneelawk/maven'
    }
}
...
```
You will likely need to add the repository to both your plugin list's repositories and your general project repositories because the repository also contains the marionette-rt library, on which all marionette-generated code depends. I may change the marionette-gradle plugin to automatically add the marionette repository to the project's general repository list in the future though.

## Generated Code
The way marionette allows a control process to control independent instances of Minecraft clients and servers is through its generated Java RMI glue code. This code is generated using the `<testSetName>GenSources` task where the `<testSetName>` is the name of the test set to generate the glue code for.

## Writing Tests
Marionette is generally designed to be used in a unit-testing framework like JUnit Jupiter. In an integration test, a Minecraft instance can be created using the `MinecraftClientInstanceBuilder` or `MinecraftServerInstanceBuilder` classes. Calling the `start()` method on them starts the associated process and returns an initializing `MinecraftClientInstance` or `MinecraftServerInstance`. These instances will wait for you to call their `startMinecraft()` method before they proceed with initialization. This is because it can be useful to register listeners with Minecraft instances once their processes have been started but before they go through any other initialization steps. Once you have performed the tests you need, you can call the `finish()` method on Minecraft instance to wait for the process to finish. Note however that the `finish()` method itself does not stop Minecraft, meaning that the instance must be shut down some other way.

Starting a Minecraft client could be done by:
```java
MinecraftClientInstanceBuilder builder = new MinecraftClientInstanceBuilder("client");
MinecraftClientInstance minecraft = builder.start();
minecraft.startMinecraft();

// wait for the user to close Minecraft
minecraft.finish()
```

## Running Tests
Because of marionette tests' need for integration with the development environment, they cannot be run using the normal `gradle test` task and must instead be run in their own `marionetteTest` or `marionette<testSetName>Test` task. This is because these tests rely on specific system properties to detect the correct placements of files in the development environment. In order to run all tests from all test sets, use the task `marionetteTestAll`.