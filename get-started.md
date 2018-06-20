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
compile group: 'com.radix', name: 'client', version: '0.9.0'
```

# Bootstrap and Connect
Start by specifying the universe and method of bootstrapping into the network.
```
static {
    RadixUniverse.boostrap(Bootstrap.SUNSTONE); // Bootstrap.ALPHANET is the mainnet
}
```

# Display Network Updates

To display the state of your network connections, you can hook into the network status via `statusUpdates`:

```
RadixUniverse.getInstance()
    .getNetwork()
    .getStatusUpdates()
    .subscribe(System.out::println);
```