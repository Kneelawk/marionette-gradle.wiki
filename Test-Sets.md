# Test Sets
Test sets are groups of integrations tests. Different test sets are compiled and run separately.

In order to run the default `marionette` test set, use the `marionetteTest` task. For all other test sets, use the respective `marionette<testSetName>Test` task. In order to run all tests from all test sets, use the `marionetteTestAll` task.

## Basic Configuration
Test sets can be configured in the `build.gradle` file in the `marionette.testSets` block:
```gradle
...

marionette {
    testSets {
        marionette {
            ...
        }
    }
}
...
```
The block above configures the default test set called `marionette`.

You can create as many test sets as you need. To add two new test sets, one called `foo` and one called `bar`, you would use:
```gradle
marionette {
    testSets {
        foo {
            ...
        }
        bar {
            ...
        }
    }
}
```
Note that the `marionette` test set is created by default.

### JUnit configuration
JUnit Jupiter can be enabled on tests by calling the `useJUnitPlatform()` in the base `marionette` configuration block to enable for all test sets or inside the test set configuration block to enable for a specific test.

To enable JUnit Jupiter for all tests:
```gradle
marionette {
    useJUnitPlatform()
    ...
}
```

To enable JUnit Jupiter for just one test set:
```gradle
marionette {
    testSets {
        <testSetName> {
            useJUnitPlatform()
        }
    }
}
```

Currently, JUnit Jupiter is the only supported testing framework.

## Source Sets
Each test set adds 3 new source sets: `<testSetName>Api`, `<testSetName>Mod`, and `<testSetName>Test`. For example, the default `marionette` test set adds source sets called `marionetteApi`, `marionetteMod`, and `marionetteTest`.

The `<testSetName>Mod` source set contains sources that are run as a mod on Minecraft every time a Minecraft process is run as a part of the test set. In order for the mod source set to be useful, you must add your own `fabric.mod.json` file specific to the test mod.

The `<testSetName>Test` source set contains sources that are run as gradle tests. These are the sources that control how the different Minecraft processes work together during an integration test.

The `<testSetName>Api` source set contains sources that are common to both the Minecraft processes and the control process.