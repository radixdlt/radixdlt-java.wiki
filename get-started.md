# Installation

There are two methods of installing the radixdlt-java library:
* as a JAR library
* as a Gradle Project

## JAR Library

Build the JAR:

```
./gradlew build
```
You can then use `radixdlt-java-1.0-SNAPSHOT.jar` found in `radixdlt-java/build/libs/` in your Java/Android application.


## Gradle (NOT IMPLEMENTED YET)
Install `radixdlt-java` via gradle:
```
compile group: 'com.radix', name: 'client', version: '1.0.0'
```

# Bootstrap and Connect
Start by initializing the Radix Universe via `RadixUniverse.initialize`:
```
static {
    RadixUniverse.initialize("localhost");
}
```
This will initialize the connections to the network via the bootstrap node `"localhost"`. To connect to the testnet, please message Josh (<josh@radixdlt.com>) for the testnet bootstrap node.

# Display Network Updates

To display the state of your network connections, you can hook into the network status via `statusUpdates`:

```
RadixUniverse.getInstance()
    .network()
    .statusUpdates()
    .subscribe(System.out::println);
```

# Disconnect

To disconnect:

```
RadixUniverse.getInstance().disconnect();
```
