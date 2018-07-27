# Read and Write Atoms on the Ledger

Atoms are the basic building blocks of everything on a Radix Ledger. Learning how to read and write atoms will allow a developer to develop a multitude of decentralized apps.
## Read Atoms
### Unencrypted Payloads

To read unencrypted payload atoms at an address for an application with id `example-application`:

```
// Subscribe to all atoms past and future and print the String payload of each one out
RadixUniverse.getInstance()
		.getLedger()
		.getAllAtoms(new RadixAddress(ADDRESS_BASE58).getUID(), ApplicationPayloadAtom.class)
		.filter(atom -> atom.getApplicationId().equals("example-application"))
		.map(ApplicationPayloadAtom::getPayload)
		.map(Payload::getBytes)
		.map(String::new) // deserialize here
		.subscribe(System.out::println);

```

### Encrypted Payloads

To decrypt encrypted payload atoms at an address for an application with id `example-application`:

```
// Subscribe to all atoms past and future, decrypt and print the String payload of each one
RadixUniverse.getInstance()
		.getLedger()
		.getAllAtoms(new RadixAddress(TO_ADDRESS_BASE58).getUID(), ApplicationPayloadAtom.class)
		.filter(atom -> atom.getApplicationId().equals("example-application"))
		.map(ApplicationPayloadAtom::getEncryptedPayload)
		.flatMapSingle(radixIdentity::decrypt)
		.map(String::new) // deserialize here
		.subscribe(System.out::println);
```

## Write Atoms

### Unencrypted Payloads

To write an unencrypted payload atom to an address for an application with id `example-application`:

```
// Construct atom with payload
UnsignedAtom unsignedAtom = new AtomBuilder()
		.applicationId("test-app-id")
		.payload("Hello World!")
		.addDestination(address)
		.buildWithPOWFee(RadixUniverse.getInstance().getLedger().getMagic(), radixIdentity.getPublicKey());


Observable.just(unsignedAtom)
		.flatMapSingle(radixIdentity::sign)
		.map(RadixUniverse.getInstance().getLedger()::submitAtom)
		.subscribe(System.out::println);
```

### Encrypted Payloads

To write an encrypted payload atom to an address for an application with id `example-application`:

```
// Construct atom with encrypted payload
UnsignedAtom unsignedAtom = new AtomBuilder()
		.applicationId("test-app-id")
		.payload("Hello World!")
		.addProtector(radixIdentity.getPublicKey()) // Only you can decrypt this payload, add other public keys to allow others to decrypt
		.addDestination(address)
		.buildWithPOWFee(RadixUniverse.getInstance().getLedger().getMagic(), radixIdentity.getPublicKey());


Observable.just(unsignedAtom)
		.flatMapSingle(radixIdentity::sign)
		.map(RadixUniverse.getInstance().getLedger()::submitAtom)
		.subscribe(System.out::println);
```